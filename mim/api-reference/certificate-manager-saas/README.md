---
description: "Certificate Manager SaaS (formerly TLS Protect Cloud) REST API: request, import, renew and retire certificates."
keywords: ["TLS Protect", "TLS Protect Cloud", "Venafi", "Certificate Manager SaaS"]
icon: cloud
---

# Certificate Manager SaaS API

Certificate Manager SaaS has two APIs. Both use the same API key and reach the same certificate inventory, so you can mix them in one integration.

| | REST | GraphQL |
| --- | --- | --- |
| **Endpoint** | `https://api.venafi.cloud` (US), plus regional URLs | `https://api.venafi.cloud/graphql` |
| **Shape** | One URL per resource and action | One endpoint; you choose the fields you get back |
| **Good for** | Single actions such as requesting, importing, or retiring a certificate | Reports and lookups that read related objects in one call |
| **Reference** | This page | [GraphQL API](../graphql/README.md) |

## Authentication

Both APIs authenticate with a Certificate Manager SaaS API key sent in the `tppl-api-key` HTTP header. Keep it secret, and don't commit it to source control.

## Region URLs

The REST API is served from the region that hosts your tenant. HTTPS is required for every request.

{% tabs %}
{% tab title="US" %}
`https://api.venafi.cloud`
{% endtab %}
{% tab title="EU" %}
`https://api.eu.venafi.cloud`
{% endtab %}
{% tab title="AU" %}
`https://api.au.venafi.cloud`
{% endtab %}
{% tab title="UK" %}
`https://api.uk.venafi.cloud`
{% endtab %}
{% tab title="SG" %}
`https://api.sg.venafi.cloud`
{% endtab %}
{% tab title="CA" %}
`https://api.ca.venafi.cloud`
{% endtab %}
{% endtabs %}

The endpoints below are generated from the Certificate Manager – SaaS API OpenAPI specification.
