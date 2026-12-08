---
description: "Configure Prisma Access through Strata Cloud Manager (SCM): operations, setup, network, deployment, identity, GlobalProtect, objects and security APIs."
keywords: ["Strata Cloud Manager", "SCM", "Prisma Access", "SASE"]
icon: network-wired
cover: .gitbook/assets/hero-sase.png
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

# SASE Configuration

The **SASE Configuration APIs** let you configure Prisma Access through Strata Cloud Manager, the same configuration model the Strata Cloud Manager UI uses. Build a _candidate_ configuration with the objects, network, identity and security APIs, then push it with the Configuration Operations API to make it the _running_ configuration.

<a href="get-started/README.md" class="button primary" data-icon="rocket">Get started</a> <a href="get-started/make-an-api-call.md" class="button secondary" data-icon="terminal">Make your first call</a> <a href="get-started/best-practices.md" class="button secondary" data-icon="star">Best practices</a>

## How configuration flows

```mermaid
flowchart LR
    A[Service account<br/>client ID + secret] -->|OAuth 2.0 client credentials| B[Access token<br/>scope tsg_id]
    B --> C[Objects · Network · Identity<br/>GlobalProtect · Security APIs]
    C --> D[(Candidate<br/>configuration)]
    D -->|POST config-versions/candidate:push| E[Configuration job]
    E --> F[(Running<br/>configuration)]
    F --> G[Prisma Access<br/>Mobile Users · Remote Networks · Service Connections]
```

## Configuration APIs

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
      <td><i class="fa-arrows-rotate" style="color:$primary;">:arrows-rotate:</i></td>
      <td><strong>Configuration Operations</strong></td>
      <td>Load, push and track configuration versions and jobs.</td>
      <td><a href="operations/README.md">operations</a></td>
    </tr>
    <tr>
      <td><i class="fa-folder-tree" style="color:$primary;">:folder-tree:</i></td>
      <td><strong>Configuration Setup</strong></td>
      <td>Folders, snippets, labels, variables and device onboarding.</td>
      <td><a href="setup/README.md">setup</a></td>
    </tr>
    <tr>
      <td><i class="fa-network-wired" style="color:$primary;">:network-wired:</i></td>
      <td><strong>Network Configuration</strong></td>
      <td>Interfaces, zones, IKE/IPsec, logical and virtual routers.</td>
      <td><a href="network/README.md">network</a></td>
    </tr>
    <tr>
      <td><i class="fa-globe" style="color:$primary;">:globe:</i></td>
      <td><strong>Network Deployment</strong></td>
      <td>Remote networks, service connections, bandwidth allocations, internal DNS.</td>
      <td><a href="deployment/README.md">deployment</a></td>
    </tr>
    <tr>
      <td><i class="fa-id-badge" style="color:$primary;">:id-badge:</i></td>
      <td><strong>Identity Services</strong></td>
      <td>Authentication profiles, LDAP, RADIUS, SAML, Kerberos, certificates.</td>
      <td><a href="identity/README.md">identity</a></td>
    </tr>
    <tr>
      <td><i class="fa-mobile-screen" style="color:$primary;">:mobile-screen:</i></td>
      <td><strong>GlobalProtect</strong></td>
      <td>Agents, apps, tunnels and infrastructure for mobile users.</td>
      <td><a href="globalprotect/README.md">globalprotect</a></td>
    </tr>
    <tr>
      <td><i class="fa-cubes" style="color:$primary;">:cubes:</i></td>
      <td><strong>Objects</strong></td>
      <td>Addresses, services, applications, tags, schedules, EDLs.</td>
      <td><a href="objects/README.md">objects</a></td>
    </tr>
    <tr>
      <td><i class="fa-shield-halved" style="color:$primary;">:shield-halved:</i></td>
      <td><strong>Security Services</strong></td>
      <td>Security rules, security profiles, decryption, URL filtering.</td>
      <td><a href="security/README.md">security</a></td>
    </tr>
  </tbody>
</table>

## Authenticate in one call

{% tabs %}
{% tab title="cURL" %}
```bash
curl -d "grant_type=client_credentials&scope=tsg_id:$TSG_ID" \
  -u "$CLIENT_ID:$CLIENT_SECRET" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -X POST https://auth.apps.paloaltonetworks.com/oauth2/access_token
```
{% endtab %}

{% tab title="Python" %}
```python
import os, requests

resp = requests.post(
    "https://auth.apps.paloaltonetworks.com/oauth2/access_token",
    auth=(os.environ["CLIENT_ID"], os.environ["CLIENT_SECRET"]),
    data={"grant_type": "client_credentials", "scope": f"tsg_id:{os.environ['TSG_ID']}"},
)
token = resp.json()["access_token"]

addresses = requests.get(
    "https://api.strata.paloaltonetworks.com/config/objects/v1/addresses",
    params={"folder": "Shared"},
    headers={"Authorization": f"Bearer {token}"},
)
print(addresses.json())
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Changes made with the configuration APIs land in the **candidate** configuration. Nothing reaches your Prisma Access deployment until you [push the candidate](operations/README.md).
{% endhint %}

<button type="button" class="button secondary" data-action="ask" data-query="How do I push a candidate configuration with the Strata Cloud Manager API?" data-icon="gitbook-assistant">How do I push a configuration?</button> <button type="button" class="button secondary" data-action="ask" data-query="How do I create a security rule in the Mobile Users folder with the SASE API?" data-icon="gitbook-assistant">How do I create a security rule?</button>
