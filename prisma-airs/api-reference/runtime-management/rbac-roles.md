---
description: "Strata Cloud Manager roles and OAuth 2.0 scopes that control access to the AI Runtime Management API."
icon: user-lock
---

# AI Runtime OAuth 2.0 and RBAC roles

Role-Based Access Control (RBAC) in Strata Cloud Manager now allows you to enforce granular permissions for the Prisma AIRS AI Runtime APIs. For a comprehensive overview of Strata Cloud Manager roles, refer to the [Roles Overview](https://app.gitbook.com/s/q1x95ylgss6wp0JkicqK/guides/get-started/roles) document.

The primary roles relevant to Prisma AIRS AI Runtime API are:

| User Role | Permission |
| --- | --- |
| Superuser | Has full access to all API endpoints, including the ability to perform CRUD (Create, Read, Update, Delete) operations on API keys security profiles, and custom topics. |
| View Only Administrator | Provides read-only access to entities like security profiles, API keys, and custom applications. |
| CUSTOM ROLES: (custom-role-name) | Allows administrators to define a custom role with specific permissions. You can assign granular permissions for Prisma AIRS AI Runtime APIs by selecting from a list of permissions such as `airs_api.ai_sec_profile`, `airs_api.api_keys`, `airs_api.custom_topic`, and more. Create a custom role with specific permissions for each entity, allowing you to assign granular CRUD (Create, Read, Update, Delete) operations. <br> To create a custom role: <br> * Navigate to **Strata Cloud Manager > Identity & Access > Roles > Custom Roles**. <br> * Select **Add Custom Role**, and then select the **API** tab. <br> Select the permissions for the AI Runtime Security API endpoints and the CRUD operations for each.<br>![RBAC custom roles for Prisma AIRS Runtime Security](https://raw.githubusercontent.com/PaloAltoNetworks/pan.dev/master/static/prisma/img/prisma-airs-custom-api-roles-permissions.png) <br> ![Granular permissions](https://raw.githubusercontent.com/PaloAltoNetworks/pan.dev/master/static/prisma/img/prisma-airs-custom-role-granular-permissions.png)|
