---
title: "Auto-merge for contributors in Lorem Dynamics"
---

## TL;DR

Lorem Dynamics offers three ways to merge user identities: auto-merge runs continuously in the background and unifies matching accounts within 24 hours, ad-hoc merge lets you merge users immediately on demand, and bulk merge enables you to review and merge multiple suggested user pairs at once.

---

## Understand how user merging works

**User merging** in Lorem Dynamics ensures clean, accurate user data by
unifying identities across Git and project management tools. This prevents duplicate
users and improves visibility into developer activity across the platform.

A single person may appear multiple times due to different email addresses,
usernames, or authentication methods. Lorem Dynamics provides three merge methods to
consolidate these records into a single **platform user**:

- **Auto-merge** – Runs continuously in the background and merges matching accounts automatically within 24 hours
- **Ad-hoc merge** – Lets you merge users immediately on demand
- **Bulk merge** – Presents suggested merge candidates so admins can review and merge multiple user pairs at once

This improves:

- Accuracy across dashboards and reports
- Clarity in team- and user-level insights
- Data integrity for billing and licensing

---

## Configure auto-merge

<div class="note-callout">
 Auto-merge runs automatically in the background and is <strong>enabled by default</strong>.
 No configuration is required.
</div>

Auto-merge consolidates user identities across connected systems such as
**GitHub**, **GitLab**, **Bitbucket**,
**Jira**, and **Azure DevOps**.

Lorem Dynamics automatically merges user records when at least one of the following
conditions is met:

- **Matching email address** – The same email appears across Git or
  project management tools
- **Matching provider ID** – Identical external IDs from supported
  providers (for example, GitHub, GitLab, Jira, or Azure DevOps)

Auto-merge is designed for **high accuracy** and runs continuously in
the background. When a confident match exists, the identities are unified
automatically **within 24 hours**.

---

## Merge users ad-hoc

Use ad-hoc merge when you need to merge users immediately instead of waiting for
auto-merge to process them within 24 hours. This is useful when you need instant
data consolidation or when users cannot be confidently matched automatically (for
example, different email addresses across systems).

To merge users ad-hoc:

1. Navigate to **Settings > Users & Teams > Users**
2. Select the user account you want to merge
3. Click the **Merge Account** action
4. Select a **Primary Account**, which becomes the authoritative identity across Lorem Dynamics
5. Confirm the merge

The merge takes effect immediately.

---

## Merge users in bulk

Use bulk merge when you need to review and merge multiple suggested user pairs at once.
This is useful when onboarding new systems or performing large-scale identity cleanup.

Bulk merge uses Lorem Dynamics confidence scoring to identify likely matches.
Administrators can adjust the confidence threshold to review more or fewer suggested merges before approving them.

To merge users in bulk:

1. Navigate to **Settings > Users & Teams > Users**
2. Click **Bulk Merge**
3. Review the suggested merge candidates
4. Adjust the confidence threshold if needed
5. Select or deselect the merge suggestions you want to apply
6. Review the designated **Primary Account** for each merge
7. Click **Merge**

All selected merges process immediately.

---

## Understand primary account behavior

When you merge users, whether ad-hoc or bulk, you designate one account as primary:

- The primary account defines the user's name, email, avatar, and permissions
- Permissions are inherited only from the primary account
- Team memberships from all merged accounts are combined
- Historical activity from secondary accounts is preserved

---

## Understand why user merging matters

By maintaining a unified user identity model, user merging:

- Prevents inflated user counts
- Improves billing and license accuracy
- Ensures developer activity is attributed correctly
- Provides clearer, more reliable engineering metrics

The result is a cleaner data model and more trustworthy insights across Lorem Dynamics.
