---
description: "Changes to the Strata Cloud Manager configuration APIs used to configure Prisma Access, newest first."
icon: network-wired
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: false
  outline:
    visible: false
  pagination:
    visible: false
---

# SASE Configuration API release notes

Changes to the Strata Cloud Manager configuration APIs that configure Prisma Access (operations, setup, network, deployment, identity, GlobalProtect, objects and security), newest first. Filter by API area or change type with the tags, or subscribe to the RSS feed.

{% hint style="info" %}
These entries are the SASE configuration entries from the [Strata Cloud Manager API release notes](https://pan.dev/scm/docs/release-notes/release-notes/) on pan.dev. Entries for other Strata Cloud Manager services (NGFW-only, posture management, DNS resolver and others) are left out.
{% endhint %}

{% updates format="full" %}
{% update date="2026-10-01" tags="updated,security,breaking" %}
## CloudNGFW, NGFW, SASE — Security Services

Updated the Zone Protection Profile schema in the Security Services API across all deployment types (CloudNGFW, NGFW, SASE). Flood protection property names have been normalized from hyphenated format to underscore format for consistency with the rest of the API.

| Previous Name | New Name |
| ------------- | -------- |
| `tcp-syn` | `tcp_syn` |
| `syn-cookies` | `syn_cookies` |
| `other-ip` | `other_ip` |
| `alarm-rate` | `alarm_rate` |
| `activate-rate` | `activate_rate` |
| `maximal-rate` | `maximal_rate` |
| `max-concurrent-limit` | `max_concurrent_limit` |

{% hint style="warning" %}
**Breaking Change**

If your integration references the previous hyphenated property names in Zone Protection Profile flood-protection settings, update them to the new underscore format.
{% endhint %}
{% endupdate %}

{% update date="2026-09-01" tags="updated,network" %}
## NGFW, SASE — Logical Routers API

Updated Logical Routers API for NGFW and SASE. Use these APIs to list, create, retrieve, update, and delete logical routers.

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/logical-routers` | List logical routers |
| POST | `/logical-routers` | Create a logical router |
| GET | `/logical-routers/{id}` | Get a logical router |
| PUT | `/logical-routers/{id}` | Update a logical router |
| DELETE | `/logical-routers/{id}` | Delete a logical router |

See [Logical Routers API](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/network/logical-routers) for full details.
{% endupdate %}

{% update date="2026-09-01" tags="updated,network" %}
## NGFW, SASE — Virtual Routers API

Updated Virtual Routers API for NGFW and SASE. Use these APIs to list, create, retrieve, update, and delete virtual routers.

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/virtual-routers` | List virtual routers |
| POST | `/virtual-routers` | Create a virtual router |
| GET | `/virtual-routers/{id}` | Get a virtual router |
| PUT | `/virtual-routers/{id}` | Update a virtual router |
| DELETE | `/virtual-routers/{id}` | Delete a virtual router |

See [Virtual Routers API](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/network/virtual-routers) for full details.
{% endupdate %}

{% update date="2026-09-01" tags="updated,network" %}
## NGFW, SASE — VR Routing Profiles API

Updated VR Routing Profiles API for NGFW and SASE. Manage BGP, OSPF, OSPFv3, BFD, and redistribution profiles for virtual routers.

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/bgp-vr-auth-profiles` | List BGP VR auth profiles |
| POST | `/bgp-vr-auth-profiles` | Create a BGP VR auth profile |
| GET | `/ospf-vr-auth-profiles` | List OSPF VR auth profiles |
| POST | `/ospf-vr-auth-profiles` | Create an OSPF VR auth profile |
| GET | `/vr-bfd-profiles` | List VR BFD profiles |

<details>

<summary>View all endpoints (30)</summary>


| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/bgp-vr-auth-profiles` | List BGP VR auth profiles |
| POST | `/bgp-vr-auth-profiles` | Create a BGP VR auth profile |
| GET | `/bgp-vr-auth-profiles/{id}` | Get a BGP VR auth profile |
| PUT | `/bgp-vr-auth-profiles/{id}` | Update a BGP VR auth profile |
| DELETE | `/bgp-vr-auth-profiles/{id}` | Delete a BGP VR auth profile |
| GET | `/ospf-vr-auth-profiles` | List OSPF VR auth profiles |
| POST | `/ospf-vr-auth-profiles` | Create an OSPF VR auth profile |
| GET | `/ospf-vr-auth-profiles/{id}` | Get an OSPF VR auth profile |
| PUT | `/ospf-vr-auth-profiles/{id}` | Update an OSPF VR auth profile |
| DELETE | `/ospf-vr-auth-profiles/{id}` | Delete an OSPF VR auth profile |
| GET | `/ospfv3-vr-auth-profiles` | List OSPFv3 VR auth profiles |
| POST | `/ospfv3-vr-auth-profiles` | Create an OSPFv3 VR auth profile |
| GET | `/ospfv3-vr-auth-profiles/{id}` | Get an OSPFv3 VR auth profile |
| PUT | `/ospfv3-vr-auth-profiles/{id}` | Update an OSPFv3 VR auth profile |
| DELETE | `/ospfv3-vr-auth-profiles/{id}` | Delete an OSPFv3 VR auth profile |
| GET | `/vr-bfd-profiles` | List VR BFD profiles |
| POST | `/vr-bfd-profiles` | Create a VR BFD profile |
| GET | `/vr-bfd-profiles/{id}` | Get a VR BFD profile |
| PUT | `/vr-bfd-profiles/{id}` | Update a VR BFD profile |
| DELETE | `/vr-bfd-profiles/{id}` | Delete a VR BFD profile |
| GET | `/vr-redistribution-profiles` | List VR redist profiles |
| POST | `/vr-redistribution-profiles` | Create a VR redist profile |
| GET | `/vr-redistribution-profiles/{id}` | Get a VR redist profile |
| PUT | `/vr-redistribution-profiles/{id}` | Update a VR redist profile |
| DELETE | `/vr-redistribution-profiles/{id}` | Delete a VR redist profile |
| GET | `/vr-redistribution-profiles-ipv6` | List VR redist IPv6 profiles |
| POST | `/vr-redistribution-profiles-ipv6` | Create a VR redist IPv6 profile |
| GET | `/vr-redistribution-profiles-ipv6/{id}` | Get a VR redist IPv6 profile |
| PUT | `/vr-redistribution-profiles-ipv6/{id}` | Update a VR redist IPv6 profile |
| DELETE | `/vr-redistribution-profiles-ipv6/{id}` | Delete a VR redist IPv6 profile |

</details>

See [VR Routing Profiles API](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/network/vr-routing-profiles) for full details.
{% endupdate %}

{% update date="2026-08-01" tags="new,network" %}
## NGFW, SASE — Routing APIs

New R3 routing APIs introduce Logical Routers, Virtual Routers, and VR Routing Profiles for both NGFW and SASE platforms, enabling programmatic management of routing topologies and routing policy profiles.

<details>

<summary>View endpoints</summary>


**NGFW Logical Routers**

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/config/network/v1/logical-routers` | List logical routers |
| POST | `/config/network/v1/logical-routers` | Create a logical router |
| GET | `/config/network/v1/logical-routers/{id}` | Get a logical router |
| PUT | `/config/network/v1/logical-routers/{id}` | Update a logical router |
| DELETE | `/config/network/v1/logical-routers/{id}` | Delete a logical router |

**NGFW Virtual Routers**

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/config/network/v1/virtual-routers` | List virtual routers |
| POST | `/config/network/v1/virtual-routers` | Create a virtual router |
| GET | `/config/network/v1/virtual-routers/{id}` | Get a virtual router |
| PUT | `/config/network/v1/virtual-routers/{id}` | Update a virtual router |
| DELETE | `/config/network/v1/virtual-routers/{id}` | Delete a virtual router |

**NGFW VR Routing Profiles**

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/config/network/v1/vr-routing-profiles` | List VR routing profiles |
| POST | `/config/network/v1/vr-routing-profiles` | Create a VR routing profile |
| GET | `/config/network/v1/vr-routing-profiles/{id}` | Get a VR routing profile |
| PUT | `/config/network/v1/vr-routing-profiles/{id}` | Update a VR routing profile |
| DELETE | `/config/network/v1/vr-routing-profiles/{id}` | Delete a VR routing profile |

**SASE Logical Routers**

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/config/network/v1/logical-routers` | List logical routers |
| POST | `/config/network/v1/logical-routers` | Create a logical router |
| GET | `/config/network/v1/logical-routers/{id}` | Get a logical router |
| PUT | `/config/network/v1/logical-routers/{id}` | Update a logical router |
| DELETE | `/config/network/v1/logical-routers/{id}` | Delete a logical router |

**SASE Virtual Routers**

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/config/network/v1/virtual-routers` | List virtual routers |
| POST | `/config/network/v1/virtual-routers` | Create a virtual router |
| GET | `/config/network/v1/virtual-routers/{id}` | Get a virtual router |
| PUT | `/config/network/v1/virtual-routers/{id}` | Update a virtual router |
| DELETE | `/config/network/v1/virtual-routers/{id}` | Delete a virtual router |

**SASE VR Routing Profiles**

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/config/network/v1/vr-routing-profiles` | List VR routing profiles |
| POST | `/config/network/v1/vr-routing-profiles` | Create a VR routing profile |
| GET | `/config/network/v1/vr-routing-profiles/{id}` | Get a VR routing profile |
| PUT | `/config/network/v1/vr-routing-profiles/{id}` | Update a VR routing profile |
| DELETE | `/config/network/v1/vr-routing-profiles/{id}` | Delete a VR routing profile |

</details>

See [NGFW Network Services APIs](https://pan.dev/scm/api/config/ngfw/network/network-api/) and [SASE Network Services APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/network) for full details.
{% endupdate %}

{% update date="2026-08-01" tags="new,objects" %}
## NGFW, SASE — Application Tags API

New R3 Application Tags APIs enable management of application tag definitions for both NGFW and SASE platforms, supporting dynamic policy grouping and application classification workflows.

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/config/objects/v1/application-tags` | List application tags |
| POST | `/config/objects/v1/application-tags` | Create an application tag |
| GET | `/config/objects/v1/application-tags/{id}` | Get an application tag |
| PUT | `/config/objects/v1/application-tags/{id}` | Update an application tag |
| DELETE | `/config/objects/v1/application-tags/{id}` | Delete an application tag |

See [NGFW Network Services APIs](https://pan.dev/scm/api/config/ngfw/network/network-api/) and [SASE Network Services APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/network) for full details.
{% endupdate %}

{% update date="2026-08-01" tags="updated,deployment" %}
## SASE — Deployment Services API

R3 update to the Deployment Services API introduces expanded service management capabilities for SASE deployments.

See [SASE Network Services APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/network) for full details.
{% endupdate %}

{% update date="2026-08-01" tags="updated,network" %}
## NGFW, SASE — Network Services API

R3 release of the Network Services API for both NGFW and SASE platforms with updated schemas and expanded endpoint coverage.

See [NGFW Network Services APIs](https://pan.dev/scm/api/config/ngfw/network/network-api/) and [SASE Network Services APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/network) for full details.
{% endupdate %}

{% update date="2026-08-01" tags="updated,operations,setup" %}
## Config Operations, Config Setup, Device Onboarding — R3 Updates

R3 release updates across Config Operations, Config Setup, and Device Onboarding APIs for SASE, NGFW, and Cloud NGFW platforms with improved schemas and additional endpoint coverage.

See [Configuration Operations APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/operations) for full details.
{% endupdate %}

{% update date="2026-08-01" tags="updated,security,objects,identity" %}
## Identity Services, Security Services, Objects — R3 Updates

R3 release updates to Identity Services, Security Services, and Objects APIs across SASE, NGFW, and Cloud NGFW platforms with schema improvements and expanded resource management capabilities.

See [Identity Services APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/identity), [Security Services APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/security), and [Objects APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/objects) for full details.
{% endupdate %}

{% update date="2026-07-01" tags="new,network" %}
## Network Configuration — Generate PPK Key

Generate a cryptographically strong Post-Quantum Pre-Shared Key (RFC 8784) for use in IKE gateway PPK configuration.

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| POST | `/config/network/v1/ike-gateways:generate-ppk` | Generate a PPK key for IKE gateways |

See [Network Services APIs](https://pan.dev/scm/api/config/ngfw/network/network-api) for full details.
{% endupdate %}

{% update date="2026-07-01" tags="updated,security,identity" %}
## Identity and Security Services — Spec Consolidation

Consolidated spec files and improved schemas across SASE, NGFW, and Cloud NGFW platforms for Identity Services and Security Services.

See [Identity Services APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/identity) for full details.
{% endupdate %}

{% update date="2026-06-01" tags="updated,network,deployment" %}
## SASE Deployment — Network Deployment Endpoints

Expanded deployment automation capabilities for SASE network configurations with new endpoints.

See [Network Deployment APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/deployment) for full details.
{% endupdate %}

{% update date="2026-06-01" tags="updated,objects" %}
## Objects Configuration — New Object Schemas

New object schemas for SASE, NGFW, and Cloud NGFW configurations that enhance configuration management across all platform types.

See [Objects APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/objects) for full details.
{% endupdate %}

{% update date="2026-05-01" tags="updated,security,network,operations" %}
## Security Services, Network Services, NGFW Operations — Additional Endpoints

Additional endpoints and schema updates across Security Services, Network Services, and NGFW Operations APIs.

See [Security Services](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/security), [Network Services](https://pan.dev/scm/api/config/ngfw/network/network-api/), and [NGFW Operations](https://pan.dev/scm/api/config/ngfw-operations/introduction/) for full details.
{% endupdate %}

{% update date="2026-03-01" tags="updated,security,operations" %}
## Configuration Operations, Security Services — Additional Endpoints

Additional endpoints and improvements for Configuration Operations and Security Services APIs.

See [Configuration Operations APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/operations) for full details.
{% endupdate %}

{% update date="2026-01-01" tags="new,platform" %}
## Best Practices — API Best Practices Guide

Recommended patterns for API integration, error handling, and configuration management.

See [Strata Cloud Manager Best Practices](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/guides/best-practices) for full details.
{% endupdate %}

{% update date="2025-06-01" tags="new,setup" %}
## Setup — Snippet Sharing APIs

Reusable configuration templates that can be shared across folders and devices.

See [Snippet Sharing APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/setup/snippet-sharing) for full details.
{% endupdate %}

{% update date="2025-05-01" tags="new,security" %}
## Security Services — Unified Rulebase Policies

Introduced Security and Internet policy types for Security Rules, supporting the unified rulebase experience where traditional security rules and Web Security rules are managed through a common endpoint.

See [Security Services APIs](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/config/security) for full details.
{% endupdate %}

{% update date="2024-11-01" tags="new,platform" %}
## Strata Cloud Manager — Configuration APIs

Major platform release introducing the Strata Cloud Manager configuration APIs and [landing page](https://pan.dev/strata-cloud-manager/).

<details>

<summary>View highlights (9)</summary>


| Area | Change |
| ---- | ------ |
| API Platform FQDN | Updated to `api.strata.paloaltonetworks.com` (original `api.sase.paloaltonetworks.com` continues to work) |
| Configuration API Base Paths | Reorganized along functional lines (`/config/setup/v1`, `/config/deployment/v1`, `/config/security/v1`, `/config/objects/v1`, `/config/network/v1`, `/config/identity/v1`, `/config/device/v1`, `/config/operations/v1`) |
| POST/PUT/DELETE Query Params | Removed — resource location now specified in request body via `folder`, `snippet`, or `device` attributes |
| Security Rule Types | Added `type` attribute (`security` and `internet`) for unified rulebase |
| SCM Setup APIs | New: Folders, Snippets, Devices, Labels, Variables |
| NGFW Network Configuration | Comprehensive network management endpoints |
| NGFW Device Configuration | Device settings, HA, service routes, and more |
| Log Forwarding Configuration | Custom log forwarding profiles, HTTP/syslog server profiles |
| DoS Protection Configuration | DoS protection profiles and rules |

</details>
{% endupdate %}

{% update date="2023-03-01" tags="updated,platform" %}
## Prisma Access — Configuration Endpoints

New endpoints for Prisma Access Configuration APIs.

See [SASE Release Notes](https://pan.dev/sase/docs/release-notes/release-notes/#march-2023) for full details.
{% endupdate %}

{% update date="2022-11-01" tags="new,globalprotect" %}
## Prisma Access — Mobile Agent Endpoints

Mobile Agent (GlobalProtect) endpoints added to Prisma Access configuration.

See [SASE Release Notes](https://pan.dev/sase/docs/release-notes/release-notes/#november-2022) for full details.
{% endupdate %}

{% update date="2022-08-01" tags="updated,platform" %}
## Prisma Access Configuration, Aggregate Monitoring — Updates

New endpoints for Prisma Access Config APIs and updated Aggregate Monitoring APIs.

See [August 2022 release notes](https://pan.dev/sase/docs/release-notes/release-notes#august-2022) for full details.
{% endupdate %}

{% update date="2022-05-01" tags="updated,platform,breaking" %}
## Prisma Access — Configuration Monthly Release

Monthly release with breaking changes to Prisma Access Configuration APIs.

See [breaking changes](https://pan.dev/sase/docs/release-notes/release-notes#april-2022) for full details.
{% endupdate %}

{% endupdates %}
