# Table of contents

* [Machine Identity Management](README.md)

## Getting started <a href="#getting-started" id="getting-started"></a>

* [Welcome](welcome.md)

## Developer guides <a href="#guides" id="guides"></a>

* [Next-Gen Trust Security developer guide](guides/next-gen-trust-security/README.md "Next-Gen Trust Security")
  * [Getting started with the NGTS API](guides/next-gen-trust-security/getting-started.md)
  * [Certificate operations using vCert and a service account](guides/next-gen-trust-security/vcert-service-account.md)
  * [Importing private keys via API (PKCS8)](guides/next-gen-trust-security/importing-private-keys-pkcs8.md)
  * [Importing private keys via API (PKCS12)](guides/next-gen-trust-security/importing-private-keys-pkcs12.md)
  * [Automate TLS certificate management with vCert](guides/next-gen-trust-security/vcert-auto-cert-management.md)
* [Workload Identity Manager](guides/workload-identity-manager/README.md)
  * [Quick start guide for DevOps](guides/workload-identity-manager/quick-start-guide.md)
  * [Local configuration reference](guides/workload-identity-manager/config-yaml-reference.md)
  * [API reference for clients](guides/workload-identity-manager/api-reference-clients.md)
  * [API reference for cloud workloads](guides/workload-identity-manager/api-reference-cloud-workloads.md)
  * [Supplemental API endpoints](guides/workload-identity-manager/supplemental-api-endpoints.md)
  * [Building a container image for Workload Identity Manager that uses an HSM](guides/workload-identity-manager/container-image-hsm.md)
* [Code Sign Manager](guides/code-sign-manager/README.md)
  * [Install the Code Sign Client](guides/code-sign-manager/install.md)
  * [Authenticate using a Built-in Account](guides/code-sign-manager/auth-built-in-account.md)
  * [Perform a test signing](guides/code-sign-manager/test-signing.md)
  * [Configure the Code Sign Client](guides/code-sign-manager/configuration.md)
  * [Code Sign Client CLI reference](guides/code-sign-manager/cli-reference.md)
  * [Sample Integrations](guides/code-sign-manager/sample-integrations/README.md)
    * [Signing Android packages with apksigner](guides/code-sign-manager/sample-integrations/apksigner-integration.md)
    * [Integrating with jarsigner](guides/code-sign-manager/sample-integrations/jarsigner-integration.md)
    * [Integrating with OpenSSL](guides/code-sign-manager/sample-integrations/openssl-integration.md)
    * [Integrating with pkcs11-tool](guides/code-sign-manager/sample-integrations/pkcs11-tool-integration.md)
    * [Integrating with PowerShell](guides/code-sign-manager/sample-integrations/powershell-integration.md)
    * [Integrating with SignTool](guides/code-sign-manager/sample-integrations/signtool-integration.md)
    * [Integrating with Sigstore cosign](guides/code-sign-manager/sample-integrations/sigstore-cosign-integration.md)
    * [Integrating with U-Boot and mkimage](guides/code-sign-manager/sample-integrations/uboot-mkimage-integration.md)
  * [Notation Plugin for Code Sign Manager - Self-Hosted](guides/code-sign-manager/notationplugincsp.md)
* [Libraries, SDKs, and Tools](guides/libraries-sdks-and-tools/README.md)
  * [VCert](guides/libraries-sdks-and-tools/vcert.md)
  * [Managing connectors for your tenant](guides/libraries-sdks-and-tools/integrate-connector-into-tenant-environment.md)
  * [Sigscan](guides/libraries-sdks-and-tools/sigscan.md)
  * [CA Connector Framework](guides/libraries-sdks-and-tools/ca-framework.md)
  * [Machine Connector Framework](guides/libraries-sdks-and-tools/machine-framework.md)
  * [VenafiPS](guides/libraries-sdks-and-tools/venafips.md)
  * [Adaptable Framework](guides/libraries-sdks-and-tools/adaptable-framework/README.md)
    * [Prerequisites](guides/libraries-sdks-and-tools/adaptable-framework/prerequisites.md)
    * [Adaptable Framework overview](guides/libraries-sdks-and-tools/adaptable-framework/overview.md "Overview")
    * [Writing Adaptable Drivers](guides/libraries-sdks-and-tools/adaptable-framework/writing-drivers.md)
    * [Submitting/Updating](guides/libraries-sdks-and-tools/adaptable-framework/submitting-driver.md)
    * [Managing Your Repo](guides/libraries-sdks-and-tools/adaptable-framework/managing-repo.md)

## Partner & ecosystem <a href="#ecosystem" id="ecosystem"></a>

* [Ecosystem Design Patterns](ecosystem/design-patterns/README.md)
  * [Machine Identity Concepts](ecosystem/design-patterns/concepts.md)
  * [Guidelines & Best Practices](ecosystem/design-patterns/guidelines.md)
  * [ADC](ecosystem/design-patterns/adc/README.md)
    * [ADC design pattern: requirements & considerations](ecosystem/design-patterns/adc/requirements.md "Requirements & considerations")
    * [ADC design pattern: getting started](ecosystem/design-patterns/adc/getting-started.md "Getting started")
    * [ADC design pattern: functional testing](ecosystem/design-patterns/adc/testing.md "Functional testing")
  * [Cloud WAF](ecosystem/design-patterns/cloud-waf/README.md)
    * [Cloud WAF design pattern: requirements & considerations](ecosystem/design-patterns/cloud-waf/requirements.md "Requirements & considerations")
    * [Cloud WAF design pattern: getting started](ecosystem/design-patterns/cloud-waf/getting-started.md "Getting started")
    * [Cloud WAF design pattern: functional testing](ecosystem/design-patterns/cloud-waf/testing.md "Functional testing")
  * [Management Layer](ecosystem/design-patterns/management-layer/README.md)
    * [Management layer design pattern: requirements & considerations](ecosystem/design-patterns/management-layer/requirements.md "Requirements & considerations")
    * [Management layer design pattern: getting started](ecosystem/design-patterns/management-layer/getting-started.md "Getting started")
    * [Management layer design pattern: functional testing](ecosystem/design-patterns/management-layer/testing.md "Functional testing")
    * [Additional Resources](ecosystem/design-patterns/management-layer/resources.md)
  * [Web App Server](ecosystem/design-patterns/web-app-server/README.md)
    * [Web app server design pattern: requirements & considerations](ecosystem/design-patterns/web-app-server/requirements.md "Requirements & considerations")
    * [Web app server design pattern: getting started](ecosystem/design-patterns/web-app-server/getting-started.md "Getting started")
    * [Web app server design pattern: functional testing](ecosystem/design-patterns/web-app-server/testing.md "Functional testing")
* [Building Integrations](ecosystem/building-integrations/README.md)
  * [Building integrations for Next-Gen Trust Security](ecosystem/building-integrations/next-gen-trust-security/README.md "Next-Gen Trust Security")
    * [Adding NGTS Support to Your Integration](ecosystem/building-integrations/next-gen-trust-security/ngts-support.md)
  * [Building integrations for Certificate Manager SaaS](ecosystem/building-integrations/cm-saas.md "Certificate Manager SaaS")
  * [Building integrations for Certificate Manager Self-Hosted](ecosystem/building-integrations/certificate-manager-self-hosted/README.md "Certificate Manager Self-Hosted")
    * [Adaptable App Drivers](ecosystem/building-integrations/certificate-manager-self-hosted/tpp-adaptable.md)
  * [Integration Best Practices](ecosystem/building-integrations/best-practices.md)
* [Contributing to the Marketplace](ecosystem/marketplace/README.md)
  * [Manifest Schema Reference](ecosystem/marketplace/manifest-schema.md)

## API reference <a href="#api" id="api"></a>

* [Machine Identity API overview](api-reference/README.md "Overview")
* [Next-Gen Trust Security API](api-reference/next-gen-trust-security/README.md)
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
          spec: mim-next-gen-trust-security
    ```
* [Certificate Manager SaaS API](api-reference/certificate-manager-saas/README.md)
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
          spec: mim-certificate-manager-saas
    ```
* [Certificate Manager SaaS GraphQL API](api-reference/graphql/README.md "GraphQL API")
  * [GraphQL API authentication](api-reference/graphql/authentication.md "Authentication")
  * [GraphQL API: your first query](api-reference/graphql/first-query.md "Your first query")
  * [GraphQL API pagination](api-reference/graphql/pagination.md "Pagination")
  * [GraphQL API error handling](api-reference/graphql/error-handling.md "Error handling")
  * [Interactive Playground](https://mim.pan.dev/graphql-playground)
* [Certificate Manager Self-Hosted API](api-reference/certificate-manager-self-hosted/README.md)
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
          spec: mim-certificate-manager-self-hosted
    ```
