---
description: "Certificate Manager Self-Hosted (formerly TLS Protect Datacenter / TPP): the Trust Protection Foundation WebSDK REST API."
keywords: ["TLS Protect", "TLS Protect Datacenter", "TPP", "Venafi", "WebSDK"]
icon: server
---

# Certificate Manager Self-Hosted API

Certificate Manager Self-Hosted is driven by the **Trust Protection Foundation WebSDK**, a REST API served by your own Certificate Manager Self-Hosted server. Use it to manage certificates, policy folders, credentials, discovery, workflows, and log events across an on-premises deployment.

* **Base URL:** `https://<your-server>/vedsdk`
* **Authentication:** request an OAuth bearer token from the server's `vedauth` endpoint, then send it as `Authorization: Bearer <token>`.
* **Server variable:** in the **Test it** panel, set `dnsname` to the hostname of your Certificate Manager Self-Hosted server.

{% hint style="info" %}
Building a driver or connector for Self-Hosted? Start with [Building Integrations for Certificate Manager Self-Hosted](../../ecosystem/building-integrations/certificate-manager-self-hosted/README.md) and the [Adaptable Framework](../../guides/libraries-sdks-and-tools/adaptable-framework/README.md).
{% endhint %}

The endpoints below are generated from the Trust Protection Foundation WebSDK OpenAPI specification.
