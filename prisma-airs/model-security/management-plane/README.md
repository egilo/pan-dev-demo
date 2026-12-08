---
keywords: ["SCSG", "Supply Chain Security Groups", "security groups"]
description: "Manage Supply Chain Security Groups (SCSGs), security rules and per-artifact rule overrides."
icon: sliders
---

# AI Model Security Management Plane API

The Management Plane handles interactions with **Supply Chain Security Groups (SCSGs)**, security rules, and per-artifact overrides. You can configure multiple security groups per tenant, each with its own combination of built-in and custom rules, and bind them to the artifact types you want to scan.

* **Base URL:** `https://api.sase.paloaltonetworks.com/aims/mgmt`
* **Authentication:** `Authorization: Bearer <token>` (OAuth 2.0 access token from Strata Cloud Manager)
* **Workspaces:** send `x-workspace-id` to scope requests to a workspace.

The endpoints below are generated from the Supply Chain Security Management API OpenAPI specification.
