# AWS OIDC & GitHub App Setup for jiva-release

One-time setup steps required before repos can use the `jiva-release` reusable workflow.

## 1. AWS OIDC Identity Provider

Create the GitHub OIDC provider in your AWS account so GitHub Actions can assume IAM roles without long-lived credentials.

```bash
aws iam create-open-id-connect-provider \
  --url "https://token.actions.githubusercontent.com" \
  --client-id-list "sts.amazonaws.com" \
  --thumbprint-list "6938fd4d98bab03faadb97b34396831e3780aea1"
```

> The thumbprint may change over time. Verify the current value in the
> [GitHub docs](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services#adding-the-identity-provider-to-aws).

## 2. IAM Role for S3 Upload

Create an IAM role that GitHub Actions can assume via OIDC. The trust policy scopes access to the `RedmondAI` org.

### Trust policy (`trust-policy.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:RedmondAI/*:*"
        }
      }
    }
  ]
}
```

### Permission policy (`s3-upload-policy.json`)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::fngs-jiva/*"
    }
  ]
}
```

### Create the role

```bash
# Replace <ACCOUNT_ID> in trust-policy.json first

aws iam create-role \
  --role-name github-actions-jiva-release \
  --assume-role-policy-document file://trust-policy.json

aws iam put-role-policy \
  --role-name github-actions-jiva-release \
  --policy-name jiva-s3-upload \
  --policy-document file://s3-upload-policy.json
```

Note the role ARN (e.g., `arn:aws:iam::<ACCOUNT_ID>:role/github-actions-jiva-release`).
Store it as the org-level secret `AWS_ROLE_ARN`.

## 3. GitHub App for Cross-Repo PRs

The workflow needs to create PRs against `jiva-config` from other repos. A GitHub App provides scoped, short-lived tokens for this.

### Create the app

1. Go to **GitHub > Settings > Developer settings > GitHub Apps > New GitHub App**
   (or org-level: `https://github.com/organizations/RedmondAI/settings/apps/new`)
2. Settings:
   - **Name:** `jiva-release-bot` (or similar)
   - **Homepage URL:** `https://github.com/RedmondAI/.github`
   - **Webhook:** Uncheck "Active" (no webhook needed)
   - **Permissions:**
     - Repository permissions:
       - **Contents:** Read & write
       - **Pull requests:** Read & write
   - **Where can this app be installed?** Only on this account
3. Click **Create GitHub App**
4. Note the **App ID** from the app's settings page

### Generate a private key

1. On the app settings page, scroll to **Private keys**
2. Click **Generate a private key**
3. Save the downloaded `.pem` file securely

### Install the app

1. Go to the app's **Install App** page
2. Install it on the **RedmondAI** organization
3. Select **Only select repositories** and choose `jiva-config`

### Store secrets

Add the following as **organization-level secrets** (Settings > Secrets and variables > Actions):

| Secret | Value |
|--------|-------|
| `AWS_ROLE_ARN` | `arn:aws:iam::<ACCOUNT_ID>:role/github-actions-jiva-release` |
| `JIVA_APP_ID` | The App ID from step 4 above |
| `JIVA_APP_PRIVATE_KEY` | Contents of the `.pem` file |

## 4. Caller Example

Once setup is complete, any repo can use the workflow:

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make build  # produces dist/mypackage-1.0.0.tgz
      - uses: actions/upload-artifact@v4
        with:
          name: release-artifact
          path: dist/*.tgz

  release:
    needs: build
    uses: RedmondAI/.github/.github/workflows/jiva-release.yml@main
    with:
      artifact-name: release-artifact
      artifact-filename: mypackage-1.0.0.tgz
      package-name: mypackage
      tag: ${{ github.ref_name }}
      package-yml-template: |
        name: mypackage
        version: $VERSION
        artifact: $ARTIFACT
        environment:
          prepend_path:
            PATH: "{root}/bin"
    secrets:
      aws-role-arn: ${{ secrets.AWS_ROLE_ARN }}
      github-app-id: ${{ secrets.JIVA_APP_ID }}
      github-app-private-key: ${{ secrets.JIVA_APP_PRIVATE_KEY }}
```
