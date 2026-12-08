---
description: "Submit scans of models and other AI artifacts, and retrieve results, rule evaluations, violations and findings."
icon: radar
---

# AI Model Security Data Plane API

The Data Plane handles submitting scans and retrieving scan results, rule evaluations, violations, findings, attack chains, and per-file results for any artifact type covered by a Supply Chain Security Group. Every scan is submitted against a specific security group.

* **Base URL:** `https://api.sase.paloaltonetworks.com/aims/data`
* **Authentication:** `Authorization: Bearer <token>`
* **Pagination:** list endpoints use `limit` and `skip`.

The endpoints below are generated from the Prisma AIRS Data Plane API OpenAPI specification.
