---
title: "Connect GitLab with a personal access token"
---

## TL;DR

Connect your GitLab repository to Lorem Dynamics using a personal access token (PAT) so the platform can read commit data.

### Before you start

You need a GitLab account with maintainer access to the repository and a Lorem Dynamics account with the **Integrations** permission.

### Generate a personal access token in GitLab

1. In GitLab, go to **User settings > Access tokens**.
2. Enter a name such as `lorem-dynamics`.
3. Select the `read_repository` scope — this is the equivalent of the GitHub `repo` scope.
4. Click **Create personal access token** and copy the value immediately — GitLab does not display it again.

### Add the token in Lorem Dynamics

1. In Lorem Dynamics, go to **Settings > Integrations > Git providers**.
2. Click **Connect GitLab**.
3. Enter the token in the **Personal access token** field and click **Save**.

### Review before publishing

**QUALITY: 8/10**

Confirm the following before publishing:

☐ Confirm whether GitLab fine-grained tokens (project access tokens) are supported in addition to personal access tokens.

☐ Verify the exact scope name matches the current GitLab UI.
