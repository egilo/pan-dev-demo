---
description: "Next-Gen Trust Security exposes its certificate lifecycle APIs through the Strata Cloud Manager API gateway."
icon: shield-keyhole
---

# Next-Gen Trust Security API

Next-Gen Trust Security (NGTS) exposes its certificate lifecycle APIs through the Strata Cloud Manager API gateway.

| | |
| --- | --- |
| **Endpoint** | `https://api.strata.paloaltonetworks.com/ngts` |
| **Auth** | OAuth 2.0 client credentials, Bearer access token |
| **Try it** | The **Test it** panel on each endpoint below |

## Authentication

NGTS APIs don't use API keys. To call them:

{% stepper %}
{% step %}
### Create a TSG and a service account
Create a Tenant Service Group (TSG) and a service account with the roles you need.
{% endstep %}

{% step %}
### Request an access token
Use the service account's Client ID and Client Secret to request an access token with scope `tsg_id:<TSG_ID>`.

```bash
curl -X POST 'https://auth.apps.paloaltonetworks.com/oauth2/access_token' \
  --user '<client_id>:<client_secret>' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'scope=tsg_id:<TSG_ID>'
```
{% endstep %}

{% step %}
### Call the API
Send the token as a Bearer token in the `Authorization` header of every request.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Access tokens are short-lived. Request a new one when it expires, because there are no refresh tokens.
{% endhint %}

See [Getting started with the NGTS API](../../guides/next-gen-trust-security/getting-started.md) for a full walkthrough. The endpoints below are generated from the Next-Gen Trust Security OpenAPI specification.
