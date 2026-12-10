---
title: "Set up the API gateway authentication header"
---

## TL;DR

Authenticate requests to the Lorem Dynamics REST API by including your API key in the `Authorization` header.

### Before you start

You need an API key. Go to **Settings > API > Keys** and click **Generate key** if you do not have one.

### Add the authentication header

Include the following header in every API request:

`Authorization: Bearer <your-api-key>`

Replace `<your-api-key>` with the key you copied from **Settings > API > Keys**.

### Handle authentication errors

The API returns a `401 Unauthorized` response when the key is missing or invalid. Check that you copied the full key value and that the key has not been revoked.

### Review before publishing

**QUALITY: 7/10**

Confirm the following before publishing:

☐ Confirm whether token expiry is configurable and document the default TTL if so.
