---
keywords: ["Venafi", "MIM", "TLS Protect", "Machine Identity Management"]
description: "Start here to build machine identity integrations for Palo Alto Networks Certificate Manager and Next-Gen Trust Security using the connector frameworks, SDKs, and design patterns."
---

# Machine Identity Management (MIM) developer documentation

Welcome! This guide will help you build integrations for machine identity management using Certificate Manager frameworks, SDKs, and design patterns.

## Understanding Machine Identity Management

Machine identities are digital certificates, keys, and tokens that identify and authenticate systems rather than people. They secure communications between servers, applications, containers, cloud services, and network devices using technologies like TLS/SSL, API authentication, code signing, and SSH.

### The Certificate Lifecycle Challenge

Modern security practices demand short-lived certificates with lifecycles of 30-90 days (or less). Every certificate follows a critical four-stage lifecycle:

1. **Issuance** - Requesting and receiving certificates from Certificate Authorities
2. **Deployment** - Installing certificates on target systems
3. **Renewal** - Replacing certificates before expiration
4. **Revocation** - Invalidating compromised or outdated certificates

Without automation, managing this lifecycle relies on manual tracking, spreadsheets, calendar reminders, and hope. The result? Forgotten renewals, expired certificates, and preventable outages.

### Real-World Impact

Certificate expiration is a leading cause of unplanned outages. When certificates expire, workloads become unavailable—admin interfaces lock out operators, APIs fail, and services go dark. The impact includes brand reputation damage, lost revenue, and security team escalations.

Beyond outages, compliance requirements like PCI-DSS and SOC 2 demand proper certificate management with audit trails, policy enforcement, and centralized visibility. Manual processes cannot scale to meet these demands.

{% hint style="success" %}
**Start Here: Machine Identity Concepts**

New to machine identity management? Start with [Machine Identity Concepts](ecosystem/design-patterns/concepts.md) to understand the ecosystem of issuers, consumers, and how Certificate Manager fits in.
{% endhint %}

## Why Build Integrations?

Integrations connect Certificate Manager to your infrastructure, enabling automation that solves real business problems:

**Automate Everywhere** - Remove manual steps from certificate operations. Enable teams to scale quickly while maintaining compliance and control. Support modern architectures like containers, microservices, and multi-cloud without waiting for approval bottlenecks.

**Prevent Misuse & Compromise** - Provide complete visibility and flexible policy to security teams. When application teams don't wait days for certificates, they're less likely to use unknown issuers or create shadow IT. Respond quickly to security events with automated certificate revocation and replacement.

**Modernize with Speed** - Centralize certificate management with an enterprise-wide security strategy. Automate processes, create audit trails, and remove unnecessary risk. Include security in the development process early so teams collaborate instead of creating friction.

**Stop Unnecessary Outages** - Identify and correct situations that could lead to outages before they happen. Enable shared responsibility between security, infrastructure, and development teams. Be proactive instead of reactive.

## The MIM Marketplace Ecosystem

Certificate Manager orchestrates an ecosystem of participants, each playing a specific role in the machine identity lifecycle:

![Machine Identity Participants](https://mim.pan.dev/assets/images/ecosystem-participants-TLSPC-55625f6571195e6b8b6d51e51193eadc.png)

**Issuers** (Certificate Authorities) create new machine identities. Examples include DigiCert, Let's Encrypt, Microsoft ADCS, Google CAS, and internal PKI systems.

**Consumers** use machine identities to secure traffic and authenticate services. These include web servers, load balancers, ADCs, cloud WAFs, API gateways, and containerized applications.

**Collectors** discover and inventory certificates across your infrastructure, often as part of attack surface management solutions like Palo Alto Cortex Xpanse or Tenable.

**Notifiers** send alerts and communications when events occur, connecting to platforms like Slack, PagerDuty, or Splunk.

**Provisioners** automate certificate deployment to target systems, often through tools like Terraform, Ansible, or AWS CloudFormation.

**Your Integration** connects Certificate Manager to any of these participants, extending automation to your specific infrastructure and tools.

{% hint style="info" %}
**The Certificate Manager Advantage**

You focus on your integration. Certificate Manager handles the rest—managing relationships with all issuers and consumers, policy enforcement, renewal scheduling, and compliance reporting.
{% endhint %}

## Start Building Integrations

Choose the right integration approach based on what you're connecting to Certificate Manager:

### For Certificate Authority Providers

#### CA Connectors

REST services that connect Certificate Manager to Certificate Authorities for automated certificate issuance and lifecycle management.

**Use when**: Integrating with a Certificate Authority or certificate service  
**Technologies**: Java, REST APIs, JSON  
**Learn more**: [CA Connector Framework](guides/libraries-sdks-and-tools/ca-framework.md)

### For Infrastructure & Application Teams

#### Machine Connectors

Plugins that deploy and manage certificates on servers, load balancers, and network devices.

**Use when**: Deploying certificates to infrastructure  
**Technologies**: Java, SSH, REST APIs  
**Learn more**: [Machine Connector Framework](guides/libraries-sdks-and-tools/machine-framework.md)

#### Adaptable App Drivers

PowerShell-based drivers for Certificate Manager Self-Hosted (formerly Trust Protection Platform).

**Use when**: Building lightweight integrations for Certificate Manager Self-Hosted  
**Technologies**: PowerShell, REST APIs  
**Learn more**: [Adaptable App Drivers](ecosystem/building-integrations/certificate-manager-self-hosted/tpp-adaptable.md)

### For Orchestration & Automation

#### REST API & VCert SDK

Direct programmatic integration with Certificate Manager APIs using any programming language.

**Use when**: Building custom applications or scripts  
**Technologies**: Any language, REST APIs  
**Learn more**: [VCert SDK](#vcert) | [API Documentation](api-reference/README.md)

**Not sure which to choose?** See the [Integration Decision Matrix](ecosystem/building-integrations/README.md#which-approach-do-i-need)

---

## Understand Your Use Case

Match your integration to a proven design pattern for your infrastructure type. Each pattern explains the unique challenges and automation strategies for different system categories:

### Application Delivery Controller (ADC)

Orchestrate certificate delivery to load balancers and ADCs (F5, A10, Citrix, Array Networks, etc.)

**Key Topics**: Admin interface security, application traffic security, automation to prevent outages  
**Learn more**: [ADC Design Pattern](ecosystem/design-patterns/adc/README.md)

### Cloud WAF

Automate certificate deployment to cloud-based Web Application Firewalls

**Key Topics**: Multi-app management, certificate automation, cloud integration  
**Learn more**: [Cloud WAF Pattern](ecosystem/design-patterns/cloud-waf/README.md)

### Web or Application Server

Deploy HTTPS/TLS certificates directly to web servers (Apache, IIS, Tomcat, Nginx, etc.)

**Key Topics**: Direct server deployment, keystore management (PEM, JKS, PKCS#12)  
**Learn more**: [Web/App Server Pattern](ecosystem/design-patterns/web-app-server/README.md)

### Management Layer

Integrate with centralized control/orchestration platforms (Ansible, Terraform, ServiceNow, etc.)

**Key Topics**: Management as source of truth, proactive renewal, infrastructure-as-code  
**Learn more**: [Management Layer Pattern](ecosystem/design-patterns/management-layer/README.md)

**Provisioning Models** - Understanding whether your system uses pull or push provisioning is critical to choosing the right integration approach:

* **Pull Provisioning**: Consumer or management layer retrieves certificates from Certificate Manager
* **Push Provisioning**: Certificate Manager initiates and pushes certificates to target systems

[Learn more about provisioning models and see diagrams](ecosystem/design-patterns/concepts.md#provisioning-direction)

---

## SDKs & Libraries

Pre-built tools for common integration tasks:

### VCert

Multi-language SDK for certificate enrollment, retrieval, and revocation

**Languages**: Go, Python, Java, .NET  
**Use for**: Programmatic certificate operations, custom applications  
**Learn more**: [VCert Documentation](guides/libraries-sdks-and-tools/vcert.md)

### VenafiPS

PowerShell module for Certificate Manager automation

**Use for**: Windows automation, scripting, TPP/TLS Protect Cloud integration  
**Learn more**: [VenafiPS Documentation](guides/libraries-sdks-and-tools/venafips.md)

### Notation Plugin for CodeSign Protect

Container image signing with Notation backend

**Use for**: Code signing, container security  
**Learn more**: [Notation Plugin](guides/code-sign-manager/notationplugincsp.md)

### Sigscan

Code signature validation tool for binary compliance

**Use for**: Verifying code signatures, compliance enforcement  
**Learn more**: [Sigscan Documentation](guides/libraries-sdks-and-tools/sigscan.md)

### scanafi-k8s

Kubernetes cluster scanning for machine identity discovery

**Use for**: Discovering certificates and secrets in Kubernetes  
**Learn more**: [scanafi-k8s Documentation](https://mim.pan.dev/dev-docs/tools-scanafi-k8s)

---

## REST APIs

### Certificate Manager SaaS APIs

Full REST API access to Certificate Manager SaaS (formerly TLS Protect Cloud)

**Available APIs**:

* Certificate enrollment and lifecycle management
* Policy configuration and enforcement
* Discovery and inventory
* Application management (Certificate Manager SaaS only)

[Explore API Documentation](api-reference/README.md)

### NGTS APIs

REST API access to the Next-Gen Trust Security (NGTS) platform for certificate management with OAuth 2.0 authentication.

**Key differences from CM SaaS**:

* Authentication uses OAuth 2.0 Client Credentials (not API keys)
* Application and Team resources are not applicable
* Base URL: `https://api.strata.paloaltonetworks.com/ngts`

[Explore NGTS API Documentation](https://pan.dev/scm/api/config/ngts/ngts-api/)

### GraphQL Playground

Interactive GraphQL API explorer for Certificate Manager

[Open GraphQL Playground](https://graphql.playground.pan.dev)

---

## Best Practices & Examples

### Integration Best Practices

* Error handling and logging strategies
* Authentication and credential management
* Certificate handling and validation
* Discovery and automated testing
* Security considerations

[Read Best Practices](ecosystem/building-integrations/best-practices.md)

### Design Pattern Guidelines

* Documentation standards
* Naming conventions
* Debug logging best practices
* Security considerations

[Read Guidelines](ecosystem/design-patterns/guidelines.md)

### Code Samples & Recipes

Find working examples in the Certificate Manager SaaS documentation:

* [Next-Gen Trust Security](guides/next-gen-trust-security/README.md)

---

## Next Steps

### Recommended Learning Path

For developers new to machine identity management:

1. **Understand the Fundamentals**: Read [Machine Identity Concepts](ecosystem/design-patterns/concepts.md) to understand ecosystem participants and provisioning models
2. **Explore Use Cases**: Review [Design Patterns](ecosystem/design-patterns/README.md) for your infrastructure type
3. **Choose Your Approach**: Use the [Integration Decision Matrix](ecosystem/building-integrations/README.md#which-approach-do-i-need)
4. **Start Building**: Follow the framework guide for your chosen integration type

### Quick Start Path

For experienced developers ready to build:

1. Choose your [integration type](#start-building-integrations) above
2. Review the specific framework documentation
3. Check [Best Practices](ecosystem/building-integrations/best-practices.md)
4. Start coding with reference to [API Documentation](api-reference/README.md)

---

## Getting Help

### Resources

* **GitHub Issues**: [Report bugs or request features](https://github.com/PaloAltoNetworks/pan-dev-mim-marketplace/issues)
* **Support Email**: [cybr-mis.support@paloaltonetworks.com](mailto:cybr-mis.support@paloaltonetworks.com)

### Troubleshooting

**Build errors?**

```bash
# Clean cache and rebuild
npm run clear
npm install
npm run build
```

**Integration not appearing?**

* Check `integration_metadata.json` is valid JSON
* Verify `logoFile` path is correct
* Run `node generate-gallery.js` to regenerate
* Check browser console for errors

**TypeScript errors?**

```bash
npm run typecheck
```

---

**Want to Share Your Integration?**

Once you've built an integration for your own use, you can optionally contribute it to the MIM Marketplace to help the community.

[Learn How to Contribute](ecosystem/marketplace/README.md)

**Already integrated with CM SaaS?** If you have built an API or VCert integration against Certificate Manager SaaS, we encourage you to add NGTS support. The primary changes involve switching from API key to OAuth 2.0 authentication and updating your base URL. See [Building for Next-Gen Trust Security](ecosystem/building-integrations/next-gen-trust-security/README.md) for details.

---

**Ready to build?** Start with [Machine Identity Concepts](ecosystem/design-patterns/concepts.md) to understand the fundamentals, or jump directly to [Integration Types](#start-building-integrations) if you're ready to begin.
