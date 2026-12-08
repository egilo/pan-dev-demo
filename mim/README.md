---
description: "Machine Identity Management (MIM), formerly Venafi: docs, APIs and guides for Next-Gen Trust Security (TLS Protect), Certificate Manager and Workload Identity Manager."
keywords: ["Venafi", "MIM", "TLS Protect", "Machine Identity Management"]
icon: key
cover: .gitbook/assets/hero-mim.png
coverY: 0
layout:
  width: wide
  cover:
    visible: true
    size: full
  title:
    visible: false
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: false
  pagination:
    visible: false
---

# Machine Identity Management

**Machine Identity Management** protects the digital certificates and cryptographic keys that authenticate machines, applications, and services across your infrastructure. This developer hub gives you the documentation, APIs, and guides you need to discover, deploy, and manage machine identities at scale, so you can secure your infrastructure with confidence.

<a href="welcome.md" class="button primary" data-icon="rocket">Start building</a> <a href="api-reference/README.md" class="button secondary" data-icon="brackets-curly">API reference</a> <a href="https://mim.pan.dev/marketplace" class="button secondary" data-icon="store">Integration Marketplace</a>

<table data-view="cards">
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th></th>
      <th data-hidden data-card-target data-type="content-ref"></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><i class="fa-book-open" style="color:$primary;">:book-open:</i></td>
      <td><strong>Developer Docs</strong></td>
      <td>Build and deploy machine identity integrations: architecture patterns, best practices and integration workflows.</td>
      <td><a href="welcome.md">welcome</a></td>
    </tr>
    <tr>
      <td><i class="fa-brackets-curly" style="color:$primary;">:brackets-curly:</i></td>
      <td><strong>API Reference</strong></td>
      <td>Endpoints, schemas and auth for Next-Gen Trust Security and Certificate Manager SaaS and Self-Hosted, plus GraphQL.</td>
      <td><a href="api-reference/README.md">api-reference</a></td>
    </tr>
    <tr>
      <td><i class="fa-store" style="color:$primary;">:store:</i></td>
      <td><strong>Integration Marketplace</strong></td>
      <td>Find integrations across certificate management, PKI, cloud platforms, security tools and infrastructure automation.</td>
      <td><a href="https://mim.pan.dev/marketplace">marketplace</a></td>
    </tr>
  </tbody>
</table>

## Explore

Discover our machine identity APIs and automation guides.

{% columns %}
{% column %}
### <i class="fa-plug" style="color:$primary;">:plug:</i> Explore the APIs

Browse the full REST API reference for Next-Gen Trust Security and Certificate Manager, with endpoints, schemas and authentication details.

[Open the API reference →](api-reference/README.md)
{% endcolumn %}

{% column %}
### <i class="fa-signs-post" style="color:$primary;">:signs-post:</i> Explore the guides

Follow step-by-step developer guides to automate certificate issuance, sign code and build integrations.

[Getting started with the NGTS API →](guides/next-gen-trust-security/getting-started.md)
{% endcolumn %}

{% column %}
### <i class="fa-bolt" style="color:$primary;">:bolt:</i> Test-drive Workload Identity Manager

Spin up Workload Identity Manager in minutes and start issuing just-in-time certificates.

[DevOps quick start →](guides/workload-identity-manager/quick-start-guide.md)
{% endcolumn %}
{% endcolumns %}

## Sign everything

The Code Sign Client plugs Code Sign Manager into the signing tools you already use.

<table data-view="cards">
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th data-hidden data-card-target data-type="content-ref"></th>
    </tr>
  </thead>
  <tbody>
    <tr><td><i class="fa-windows" style="color:$primary;">:windows:</i> <strong>SignTool</strong></td><td>Authenticode signing on Windows.</td><td><a href="guides/code-sign-manager/sample-integrations/signtool-integration.md">signtool</a></td></tr>
    <tr><td><i class="fa-java" style="color:$primary;">:java:</i> <strong>jarsigner</strong></td><td>Sign Java archives.</td><td><a href="guides/code-sign-manager/sample-integrations/jarsigner-integration.md">jarsigner</a></td></tr>
    <tr><td><i class="fa-android" style="color:$primary;">:android:</i> <strong>apksigner</strong></td><td>Sign Android packages.</td><td><a href="guides/code-sign-manager/sample-integrations/apksigner-integration.md">apksigner</a></td></tr>
    <tr><td><i class="fa-docker" style="color:$primary;">:docker:</i> <strong>Sigstore cosign</strong></td><td>Sign container images.</td><td><a href="guides/code-sign-manager/sample-integrations/sigstore-cosign-integration.md">cosign</a></td></tr>
  </tbody>
</table>

## Build

Collaborate with us to build connectors and expand Palo Alto Networks' machine identity ecosystem.

{% columns %}
{% column %}
### Build connectors

Build a connector to integrate an application or CA with Certificate Manager.

[Building Integrations →](ecosystem/building-integrations/README.md)
{% endcolumn %}

{% column %}
### Build with design patterns

Reusable patterns for ADCs, cloud WAFs, management layers and web app servers.

[Ecosystem Design Patterns →](ecosystem/design-patterns/README.md)
{% endcolumn %}

{% column %}
### Publish to the Marketplace

Package and list your integration with a manifest.

[Contributing to the Marketplace →](ecosystem/marketplace/README.md)
{% endcolumn %}
{% endcolumns %}

## Open source and product docs

{% columns %}
{% column %}
**Open source**

* [Palo Alto MIM on GitHub](https://github.com/Venafi)
* [cert-manager (CNCF)](https://cert-manager.io/)
* [Jetstack on GitHub](https://github.com/Jetstack)
{% endcolumn %}

{% column %}
**Product documentation**

* [Next-Gen Trust Security](https://docs.paloaltonetworks.com/next-gen-trust-security)
* [Certificate Manager SaaS](https://docs.venafi.cloud/)
* [Certificate Manager Self-Hosted](https://docs.venafi.com/)
{% endcolumn %}
{% endcolumns %}

<button type="button" class="button secondary" data-action="ask" data-query="How do I request a certificate with the Certificate Manager SaaS API?" data-icon="gitbook-assistant">How do I request a certificate?</button> <button type="button" class="button secondary" data-action="ask" data-query="How do I authenticate to the Next-Gen Trust Security API?" data-icon="gitbook-assistant">How do I authenticate to NGTS?</button>
