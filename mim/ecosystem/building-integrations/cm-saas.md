---
description: "Build integrations for Certificate Manager SaaS as containerized connectors run by a VSatellite, or as direct API clients."
---

# Building integrations for Certificate Manager SaaS

Certificate Manager SaaS (formerly TLS Protect Cloud) is the multi-tenant, cloud-hosted platform for machine identity management. Integrations run either as **connectors** — Go web services packaged as containers and executed by a VSatellite inside your network — or as direct **API** clients.

---

## Choose Your Build Path

| Approach | Use it to | Guide |
| --- | --- | --- |
| **CA Connector** | Issue certificates from a third-party Certificate Authority | [CA Connector Framework](../../guides/libraries-sdks-and-tools/ca-framework.md) |
| **Machine Connector** | Deploy and configure certificates on servers, load balancers, and network devices | [Machine Connector Framework](../../guides/libraries-sdks-and-tools/machine-framework.md) |
| **REST API** | Automate certificate operations from any language | [Certificate Manager SaaS API](../../api-reference/certificate-manager-saas/README.md) |
| **GraphQL API** | Query certificate inventory and relationships in a single round trip | [GraphQL API](../../api-reference/graphql/README.md) |
| **VCert SDK** | Enroll, retrieve, and revoke certificates from Go, Python, Java, or .NET | [VCert](../../guides/libraries-sdks-and-tools/vcert.md) |
| **VenafiPS** | Automate from PowerShell | [VenafiPS](../../guides/libraries-sdks-and-tools/venafips.md) |

Not sure whether you need a connector or a driver? See [Connectors vs. Adaptable Drivers](README.md#connectors-vs-adaptable-drivers). Connectors are the path for Certificate Manager SaaS; PowerShell Adaptable drivers apply only to [Certificate Manager Self-Hosted](certificate-manager-self-hosted/README.md).

---

## Authentication

Certificate Manager SaaS APIs authenticate with an **API key** passed in the `tppl-api-key` header:

```text
tppl-api-key: <your-api-key>
```

The base URL is region-specific, rooted at `https://api.venafi.cloud`. Use the URL for the region your tenant is provisioned in.

---

## Concepts That Affect Your Integration

Three platform concepts shape how a Certificate Manager SaaS integration is structured:

* **Applications** — logical groupings of certificates. An Application is assigned Issuing Templates, and certificate requests are made *for* an Application. If your integration requests certificates, it needs to know which Application to request against.
* **Teams** — the access-control boundary. Users belong to Teams, and Teams are granted access to Applications and Issuing Templates.
* **VSatellite** — the customer-side agent that pulls and runs connector container images. Anything a connector reaches must be reachable from the VSatellite, not from the cloud.

{% hint style="info" %}
**Applications and Teams are Certificate Manager SaaS concepts**

Neither exists in Next-Gen Trust Security. If you intend to support both platforms, avoid hard-coding a dependency on Applications — see [Adding NGTS Support](next-gen-trust-security/ngts-support.md).
{% endhint %}

---

## Deploying Your Connector

Once your connector is built and pushed to a registry, see [Managing connectors for your tenant](../../guides/libraries-sdks-and-tools/integrate-connector-into-tenant-environment.md) for adding it to a Certificate Manager SaaS tenant.

---

## Also Supporting NGTS?

Next-Gen Trust Security shares the same connector frameworks and much of the same certificate lifecycle, but differs in authentication and resource grouping. Two changes require code on your side: switching authentication and removing any dependency on Applications.

* [Building for Next-Gen Trust Security](next-gen-trust-security/README.md)
* [Adding NGTS Support to Your Integration](next-gen-trust-security/ngts-support.md)

---

## Next Steps

* [Integration Best Practices](best-practices.md) — error handling, logging, testing, and security patterns

* [Contributing to the Marketplace](../marketplace/README.md) — optional, if you want to distribute publicly
