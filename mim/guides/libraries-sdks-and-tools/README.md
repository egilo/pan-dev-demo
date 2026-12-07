---
description: "SDKs, libraries, and command-line tools for automating certificate and machine identity operations, including VCert, VenafiPS, and the connector frameworks."
---

# Libraries, SDKs, and Tools

Welcome to the Libraries & SDKs section! These tools help you integrate machine identity security into your applications.

## SDKs

**[VCert](vcert.md)**: Multi-language SDK for certificate operations

VCert simplifies certificate enrollment, retrieval, and revocation across Venafi platforms. Available in:

* Go
* Python
* Java
* .NET

**[VenafiPS](venafips.md)**: PowerShell module for Certificate Manager automation

Automate certificate operations using PowerShell. Ideal for Windows environments and scripting workflows.

---

## Integration Frameworks

**[CA Connector Framework](ca-framework.md)**: Build connectors to Certificate Authorities

REST-based framework for creating integrations with Certificate Authorities and certificate services. Build connectors that enable Certificate Manager to request, renew, and revoke certificates from your CA.

**[Machine Connector Framework](machine-framework.md)**: Build connectors for certificate deployment

Plugin framework for deploying and managing certificates on servers, load balancers, and network devices. Create connectors that automate certificate installation, renewal, and lifecycle management on infrastructure.

**[Adaptable Framework](adaptable-framework/README.md)**: PowerShell framework for TLS Protect Datacenter

Build PowerShell-based drivers for Certificate Authorities, application platforms, custom workflows, and logging. Supports Adaptable CA, Adaptable App, Adaptable Log, Adaptable Workflow, and Bulk Provisioning drivers.

---

## Specialized Tools

**[Notation Plugin for CodeSign Protect](../code-sign-manager/notationplugincsp.md)**: Container image signing

Sign and verify container images using Notation with CodeSign Protect backend.

**[Sigscan](sigscan.md)**: Code signature validation tool

Scan binaries and validate code signatures for compliance and security.

**[scanafi-k8s](https://mim.pan.dev/dev-docs/tools-scanafi-k8s)**: Kubernetes cluster scanning

Discover machine identities (certificates, secrets, keys) within Kubernetes clusters.

---

## REST APIs

For direct API integration, see:

* [Certificate Manager SaaS APIs](../../api-reference/certificate-manager-saas/README.md)
* [GraphQL Playground](https://mim.pan.dev/graphql-playground)
