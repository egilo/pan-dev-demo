---
description: "REST and GraphQL APIs for Next-Gen Trust Security, Certificate Manager SaaS and Certificate Manager Self-Hosted."
icon: brackets-curly
---

# Machine Identity API overview

Machine Identity Management exposes three REST APIs and one GraphQL API. Every REST reference on this site is generated from the product's OpenAPI specification and includes a **Test it** panel, so you can send requests from the browser.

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
      <td><i class="fa-shield-keyhole" style="color:$primary;">:shield-keyhole:</i></td>
      <td><strong>Next-Gen Trust Security</strong></td>
      <td>Certificate lifecycle APIs behind the Strata Cloud Manager API gateway. OAuth 2.0 client credentials.</td>
      <td><a href="next-gen-trust-security/README.md">ngts</a></td>
    </tr>
    <tr>
      <td><i class="fa-cloud" style="color:$primary;">:cloud:</i></td>
      <td><strong>Certificate Manager SaaS</strong></td>
      <td>REST API for requesting, importing, renewing and retiring certificates. API key authentication.</td>
      <td><a href="certificate-manager-saas/README.md">saas</a></td>
    </tr>
    <tr>
      <td><i class="fa-diagram-project" style="color:$primary;">:diagram-project:</i></td>
      <td><strong>Certificate Manager SaaS GraphQL</strong></td>
      <td>One endpoint for reports and lookups across certificates, installations and applications.</td>
      <td><a href="graphql/README.md">graphql</a></td>
    </tr>
    <tr>
      <td><i class="fa-server" style="color:$primary;">:server:</i></td>
      <td><strong>Certificate Manager Self-Hosted</strong></td>
      <td>The Trust Protection Foundation WebSDK for on-premises deployments.</td>
      <td><a href="certificate-manager-self-hosted/README.md">self-hosted</a></td>
    </tr>
  </tbody>
</table>

## Which API should I use?

| | Next-Gen Trust Security | Certificate Manager SaaS | Certificate Manager Self-Hosted |
| --- | --- | --- | --- |
| **Base URL** | `https://api.strata.paloaltonetworks.com/ngts` | `https://api.venafi.cloud` (plus regional URLs) | `https://<your-server>/vedsdk` |
| **Authentication** | OAuth 2.0 client credentials, Bearer token scoped to a TSG | `tppl-api-key` header | OAuth bearer token |
| **Interfaces** | REST | REST and GraphQL | REST (WebSDK) |
