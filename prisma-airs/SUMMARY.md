# Table of contents

* [Prisma AIRS](README.md)

## AI Runtime: API Intercept <a href="#ai-runtime" id="ai-runtime"></a>

* [Overview](ai-runtime/README.md)
* [Use cases](ai-runtime/use-cases.md)
* [Error codes](ai-runtime/error-codes.md)
* [Scan API](ai-runtime/scan-api/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-runtime-scan
    ```
* [Management API](ai-runtime/management-api/README.md)
  * [OAuth 2.0 and RBAC roles](ai-runtime/management-api/rbac-roles.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-runtime-management
    ```
* [Runtime Python SDK](ai-runtime/python-sdk/README.md)
  * [Inline (synchronous) usage](ai-runtime/python-sdk/inline-usage.md)
  * [Asyncio usage](ai-runtime/python-sdk/asyncio-usage.md)
* [Management Python SDK](ai-runtime/management-sdk/README.md)
  * [Inline (synchronous) usage](ai-runtime/management-sdk/inline-usage.md)
  * [Asyncio usage](ai-runtime/management-sdk/asyncio-usage.md)

## AI Red Teaming <a href="#red-teaming" id="red-teaming"></a>

* [Overview](red-teaming/README.md)
* [Error codes](red-teaming/error-codes.md)
* [API architecture](red-teaming/api-architecture.md)
* [Management Plane API](red-teaming/management-plane/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-redteam-management
    ```
* [Data Plane API](red-teaming/data-plane/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-redteam-data-plane
    ```
* [Network Channels API](red-teaming/network-channels/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-redteam-network-broker
    ```

## AI Model Security <a href="#model-security" id="model-security"></a>

* [Overview](model-security/README.md)
* [Error codes](model-security/error-codes.md)
* [Python SDK](model-security/python-sdk.md)
* [Management Plane API](model-security/management-plane/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-model-security-management
    ```
* [Data Plane API](model-security/data-plane/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: airs-model-security-data-plane
    ```
