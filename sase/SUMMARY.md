# Table of contents

* [SASE Configuration](README.md)

## Get started <a href="#guides" id="guides"></a>

* [Get started with SCM APIs](get-started/README.md)
  * [Service accounts](get-started/service-accounts.md)
  * [Access tokens](get-started/access-tokens.md)
  * [Tenant service groups](get-started/tenant-service-groups.md)
  * [Access token scope](get-started/scope.md)
  * [Roles and permissions](get-started/roles.md)
  * [Make your first API call](get-started/make-an-api-call.md)
* [API best practices](get-started/best-practices.md)

## SASE Configuration APIs <a href="#config" id="config"></a>

* [Configuration Operations](operations/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: sase-config-operations
    ```
* [Configuration Setup](setup/README.md)
  * [Snippet sharing](setup/snippet-sharing.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: sase-config-setup
    ```
  * [Device Onboarding](setup/device-onboarding/README.md)
    * ```yaml
      type: builtin:openapi
      props:
        models: true
        downloadLink: true
      dependencies:
        spec:
          ref:
            kind: openapi
            spec: sase-device-onboarding
      ```
* [Network Configuration](network/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: sase-network-services
    ```
  * [Logical Routers](network/logical-routers/README.md)
    * ```yaml
      type: builtin:openapi
      props:
        models: true
        downloadLink: true
      dependencies:
        spec:
          ref:
            kind: openapi
            spec: sase-logical-routers
      ```
  * [Virtual Routers](network/virtual-routers/README.md)
    * ```yaml
      type: builtin:openapi
      props:
        models: true
        downloadLink: true
      dependencies:
        spec:
          ref:
            kind: openapi
            spec: sase-virtual-routers
      ```
  * [VR Routing Profiles](network/vr-routing-profiles/README.md)
    * ```yaml
      type: builtin:openapi
      props:
        models: true
        downloadLink: true
      dependencies:
        spec:
          ref:
            kind: openapi
            spec: sase-vr-routing-profiles
      ```
* [Network Deployment](deployment/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: sase-network-deployment
    ```
* [Identity Services](identity/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: sase-identity-services
    ```
* [GlobalProtect](globalprotect/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: sase-globalprotect
    ```
* [Objects](objects/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: sase-objects
    ```
  * [Application Tags](objects/application-tags/README.md)
    * ```yaml
      type: builtin:openapi
      props:
        models: true
        downloadLink: true
      dependencies:
        spec:
          ref:
            kind: openapi
            spec: sase-application-tags
      ```
* [Security Services](security/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: sase-security-services
    ```
