# Table of contents

* [SASE Configuration](README.md)

## Get started <a href="#guides" id="guides"></a>

* [Get started with Strata Cloud Manager APIs](get-started/README.md "Get started with SCM APIs")
  * [Service accounts](get-started/service-accounts.md)
  * [Access tokens](get-started/access-tokens.md)
  * [Tenant service groups](get-started/tenant-service-groups.md)
  * [Access token scope](get-started/scope.md)
  * [Roles and permissions](get-started/roles.md)
  * [Make your first API call](get-started/make-an-api-call.md)
* [Strata Cloud Manager API best practices](get-started/best-practices.md "API best practices")

## API reference <a href="#config" id="config"></a>

* [Configuration Operations API](operations/README.md)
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
          spec: sase-config-operations
    ```
* [Configuration Setup API](setup/README.md)
  * [Snippet sharing](setup/snippet-sharing.md)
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
          spec: sase-config-setup
    ```
  * [Device Onboarding API](setup/device-onboarding/README.md)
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
            spec: sase-device-onboarding
      ```
* [Network Configuration API](network/README.md)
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
          spec: sase-network-services
    ```
  * [Logical Routers API](network/logical-routers/README.md)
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
            spec: sase-logical-routers
      ```
  * [Virtual Routers API](network/virtual-routers/README.md)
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
            spec: sase-virtual-routers
      ```
  * [VR Routing Profiles API](network/vr-routing-profiles/README.md)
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
            spec: sase-vr-routing-profiles
      ```
* [Network Deployment API](deployment/README.md)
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
          spec: sase-network-deployment
    ```
* [Identity Services API](identity/README.md)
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
          spec: sase-identity-services
    ```
* [GlobalProtect API](globalprotect/README.md)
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
          spec: sase-globalprotect
    ```
* [Objects API](objects/README.md)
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
          spec: sase-objects
    ```
  * [Application Tags API](objects/application-tags/README.md)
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
            spec: sase-application-tags
      ```
* [Security Services API](security/README.md)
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
          spec: sase-security-services
    ```
