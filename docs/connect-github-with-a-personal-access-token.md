---
title: "Connect GitHub with a personal access token"
---

## TL;DR

Connect your GitHub repository to Lorem Dynamics using a personal access token (PAT) so the platform can read commit data and surface engineering metrics.

### Before you start

You need a GitHub account with admin access to the repository you want to connect, and a Lorem Dynamics account with the **Integrations** permission.

### Generate a personal access token in GitHub

1. Go to **GitHub > Settings > Developer settings > Personal access tokens > Tokens (classic)**.
2. Click **Generate new token (classic)**.
3. Enter a note such as `lorem-dynamics`.
4. Select the `repo` scope. If your organisation uses SSO, click **Authorize** next to the organisation name.
5. Click **Generate token** and copy the value immediately — GitHub does not display it again.

### Add the token in Lorem Dynamics

1. In Lorem Dynamics, go to **Settings > Integrations > Git providers**.
2. Click **Connect GitHub**.
3. Enter the token in the **Personal access token** field and click **Save**.
4. Select the repositories you want to include and click **Confirm selection**.

Lorem Dynamics runs an initial data sync that takes up to 15 minutes for large repositories.

### Verify the connection

Go to **Settings > Integrations**. The GitHub entry shows a green **Connected** badge when the sync completes successfully.

### Review before publishing

**QUALITY: 8/10**

Confirm the following before publishing:

☐ Verify the exact menu path in the current GitHub UI — GitHub reorganises Settings periodically.

☐ Confirm whether fine-grained tokens are now supported in addition to classic tokens.
