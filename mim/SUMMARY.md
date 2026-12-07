# Table of contents

* [Machine Identity Management](README.md)

## Getting started <a href="#getting-started" id="getting-started"></a>

* [Welcome](welcome.md)

## Developer guides <a href="#guides" id="guides"></a>

* [Next-Gen Trust Security](guides/next-gen-trust-security/README.md)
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
    * [Overview](guides/libraries-sdks-and-tools/adaptable-framework/overview.md)
    * [Writing Adaptable Drivers](guides/libraries-sdks-and-tools/adaptable-framework/writing-drivers.md)
    * [Submitting/Updating](guides/libraries-sdks-and-tools/adaptable-framework/submitting-driver.md)
    * [Managing Your Repo](guides/libraries-sdks-and-tools/adaptable-framework/managing-repo.md)

## Partner & ecosystem <a href="#ecosystem" id="ecosystem"></a>

* [Ecosystem Design Patterns](ecosystem/design-patterns/README.md)
  * [Machine Identity Concepts](ecosystem/design-patterns/concepts.md)
  * [Guidelines & Best Practices](ecosystem/design-patterns/guidelines.md)
  * [ADC](ecosystem/design-patterns/adc/README.md)
    * [Requirements & Considerations](ecosystem/design-patterns/adc/requirements.md)
    * [Getting Started](ecosystem/design-patterns/adc/getting-started.md)
    * [Functional Testing](ecosystem/design-patterns/adc/testing.md)
  * [Cloud WAF](ecosystem/design-patterns/cloud-waf/README.md)
    * [Requirements & Considerations](ecosystem/design-patterns/cloud-waf/requirements.md)
    * [Getting Started](ecosystem/design-patterns/cloud-waf/getting-started.md)
    * [Functional Testing](ecosystem/design-patterns/cloud-waf/testing.md)
  * [Management Layer](ecosystem/design-patterns/management-layer/README.md)
    * [Requirements & Considerations](ecosystem/design-patterns/management-layer/requirements.md)
    * [Getting Started](ecosystem/design-patterns/management-layer/getting-started.md)
    * [Functional Testing](ecosystem/design-patterns/management-layer/testing.md)
    * [Additional Resources](ecosystem/design-patterns/management-layer/resources.md)
  * [Web App Server](ecosystem/design-patterns/web-app-server/README.md)
    * [Requirements & Considerations](ecosystem/design-patterns/web-app-server/requirements.md)
    * [Getting Started](ecosystem/design-patterns/web-app-server/getting-started.md)
    * [Functional Testing](ecosystem/design-patterns/web-app-server/testing.md)
* [Building Integrations](ecosystem/building-integrations/README.md)
  * [Next-Gen Trust Security](ecosystem/building-integrations/next-gen-trust-security/README.md)
    * [Adding NGTS Support to Your Integration](ecosystem/building-integrations/next-gen-trust-security/ngts-support.md)
  * [Certificate Manager SaaS](ecosystem/building-integrations/cm-saas.md)
  * [Certificate Manager Self-Hosted](ecosystem/building-integrations/certificate-manager-self-hosted/README.md)
    * [Adaptable App Drivers](ecosystem/building-integrations/certificate-manager-self-hosted/tpp-adaptable.md)
  * [Integration Best Practices](ecosystem/building-integrations/best-practices.md)
* [Contributing to the Marketplace](ecosystem/marketplace/README.md)
  * [Manifest Schema Reference](ecosystem/marketplace/manifest-schema.md)

## API reference <a href="#api" id="api"></a>

* [Overview](api-reference/README.md)
* [Next-Gen Trust Security](api-reference/next-gen-trust-security/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: mim-next-gen-trust-security
    ```
* [Certificate Manager SaaS](api-reference/certificate-manager-saas/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: mim-certificate-manager-saas
    ```
* [GraphQL API](api-reference/graphql/README.md)
  * [Authentication](api-reference/graphql/authentication.md)
  * [Your first query](api-reference/graphql/first-query.md)
  * [Pagination](api-reference/graphql/pagination.md)
  * [Error handling](api-reference/graphql/error-handling.md)
  * [Interactive Playground](https://mim.pan.dev/graphql-playground)
* [Certificate Manager Self-Hosted](api-reference/certificate-manager-self-hosted/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: mim-certificate-manager-self-hosted
    ```
