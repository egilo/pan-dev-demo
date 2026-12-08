# Table of contents

* [Prisma AIRS](README.md)

## AI Runtime: API Intercept <a href="#ai-runtime" id="ai-runtime"></a>

* [AI Runtime: API Intercept overview](ai-runtime/README.md "Overview")
* [AI Runtime use cases](ai-runtime/use-cases.md "Use cases")
* [AI Runtime error codes](ai-runtime/error-codes.md "Error codes")
* [AI Runtime Scan API](ai-runtime/scan-api/README.md "Scan API")
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      grouping: by-operation
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-runtime-scan
    ```
* [AI Runtime Management API](ai-runtime/management-api/README.md "Management API")
  * [AI Runtime OAuth 2.0 and RBAC roles](ai-runtime/management-api/rbac-roles.md "OAuth 2.0 and RBAC roles")
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      grouping: by-operation
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-runtime-management
    ```
* [AI Runtime Python SDK](ai-runtime/python-sdk/README.md "Runtime Python SDK")
  * [AI Runtime Python SDK: inline usage](ai-runtime/python-sdk/inline-usage.md "Inline (synchronous) usage")
  * [AI Runtime Python SDK: asyncio usage](ai-runtime/python-sdk/asyncio-usage.md "Asyncio usage")
* [AI Runtime Management Python SDK](ai-runtime/management-sdk/README.md "Management Python SDK")
  * [AI Runtime Management Python SDK: inline usage](ai-runtime/management-sdk/inline-usage.md "Inline (synchronous) usage")
  * [AI Runtime Management Python SDK: asyncio usage](ai-runtime/management-sdk/asyncio-usage.md "Asyncio usage")

## AI Red Teaming <a href="#red-teaming" id="red-teaming"></a>

* [AI Red Teaming overview](red-teaming/README.md "Overview")
* [AI Red Teaming error codes](red-teaming/error-codes.md "Error codes")
* [AI Red Teaming API architecture](red-teaming/api-architecture.md "API architecture")
* [AI Red Teaming Management Plane API](red-teaming/management-plane/README.md "Management Plane API")
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      grouping: by-operation
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-redteam-management
    ```
* [AI Red Teaming Data Plane API](red-teaming/data-plane/README.md "Data Plane API")
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      grouping: by-operation
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-redteam-data-plane
    ```
* [AI Red Teaming Network Channels API](red-teaming/network-channels/README.md "Network Channels API")
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      grouping: by-operation
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-redteam-network-broker
    ```

## AI Model Security <a href="#model-security" id="model-security"></a>

* [AI Model Security overview](model-security/README.md "Overview")
* [AI Model Security error codes](model-security/error-codes.md "Error codes")
* [AI Model Security Python SDK](model-security/python-sdk.md "Python SDK")
* [AI Model Security Management Plane API](model-security/management-plane/README.md "Management Plane API")
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      grouping: by-operation
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-model-security-management
    ```
* [AI Model Security Data Plane API](model-security/data-plane/README.md "Data Plane API")
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      grouping: by-operation
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-model-security-data-plane
    ```
