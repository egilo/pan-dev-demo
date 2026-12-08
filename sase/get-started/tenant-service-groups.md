---
description: "Tenant service groups (TSGs) contain service accounts. Each TSG is identified by its tsg_id, which you use as the access token scope."
keywords: ["TSG", "tsg_id", "tenant service group"]
icon: sitemap
---

# Tenant service groups

A tenant service group (TSG) is used by the Strata Cloud Manager to provide a logical
container which contains Strata Cloud Manager tenants and other TSGs. It is the building block for a multitenancy
hierarchy. Generally, this hierarchy is described as a series of nested tenants, where a tenant is
used to manage, monitor, and license Strata Cloud Manager products such as Prisma Access. But mechanically, a tenant
is just a TSG. The terms are often used interchangeably.

You can examine the TSG hierarchy for your installation:

- [List all tenant service groups](https://pan.dev/scm/api/tenancy/get-tenancy-v-1-tenant-service-groups)
- [List tenant service group children](https://pan.dev/scm/api/tenancy/post-tenancy-v-1-tenant-service-groups-tsg-id-operations-list-children)
- [List tenant service group ancestors](https://pan.dev/scm/api/tenancy/post-tenancy-v-1-tenant-service-groups-tsg-id-operations-list-ancestors)

TSGs serve two purposes:

1. They are used to identify the [scope](scope.md) of an access token.

2. You create one or more [service accounts](service-accounts.md) for TSGs, and
   then assign [roles](roles.md) to the service account in order to define the API
   access that the account can perform.

[Access tokens](access-tokens.md) are oAuth 2.0 compliant, which means that you
limit their reach by specifying a scope. For the Authentication Service, scope is specified in terms of TSGs.
That is, access tokens are limited to just the specified TSG (which the service account must have
access to), and the tenants that are children of the TSG.

## Create a Tenant Service Group

There are two ways to create a TSG:

1. By using the Strata Cloud Manager user interface. The first time you create a TSG,
   you must use the user interface because there's no other way for you to get an access token.

2. By using the [create a tenant service
   group](https://pan.dev/scm/api/tenancy/post-tenancy-v-1-tenant-service-groups)
   API. You can only do this if you have created a service account and generated an access token.

Either way, when you create a TSG, a TSG ID is generated. You need this unique ID when you generate
service tokens, so make a note of it.

Once you have at least one TSG, you can [create a service account](service-accounts.md).
