---
title: "Configure Slack alerts for deployment events"
---

## TL;DR

Route Lorem Dynamics deployment notifications to a Slack channel so your team sees build outcomes without leaving Slack.

### Before you start

You need the **Manage notifications** permission in Lorem Dynamics and the ability to add apps to the target Slack workspace.

### Install the Lorem Dynamics Slack app

1. Go to **Settings > Notifications > Slack**.
2. Click **Add to Slack** and follow the OAuth prompts to authorise the app in your workspace.
3. Select the channel that will receive deployment alerts and click **Allow**.

### Choose which events trigger a notification

1. In Lorem Dynamics, go to **Settings > Notifications > Slack > Events**.
2. Select one or more events: **Deployment started**, **Deployment succeeded**, **Deployment failed**.
3. Optionally, filter by environment (for example, production only).
4. Click **Save**.

### Test the integration

Click **Send test notification**. A sample message appears in the configured Slack channel within 30 seconds.

### Review before publishing

**QUALITY: 8/10**

Confirm the following before publishing:

☐ Confirm that the Slack app has been published to the Slack App Directory, or provide an alternative install URL.

☐ Verify that environment-level filtering is available on all plan tiers.
