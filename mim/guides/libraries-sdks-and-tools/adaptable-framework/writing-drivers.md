---
description: "Write Adaptable Drivers\u2014PowerShell-based integrations for application platforms and certificate authorities\u2014for Certificate Manager Self-Hosted."
---

# Writing Adaptable Drivers

Adaptable Drivers provide a way quick, easy framework to build solutions, primarily with target **application platforms** (web servers, network devices, application firewalls, etc.) and **CAs** (certificate authorities), but also to support flexible workflow and logging needs for unique environments.

{% hint style="info" %}
Adaptable Drivers support Certificate Manager Self-Hosted only. To build an integration for Certificate Manager SaaS, see the connector framework documentation for [Machine Connectors](../machine-framework.md) and [CA Connectors](../ca-framework.md).
{% endhint %}

## Getting Started

1. Read through this section on the Adaptable Framework (You're almost done!)
2. Decide which DevKit you'll need below 👇
3. Build & test your driver using the tools provided in the DevKit
4. Test your driver against Certificate Manager Self-Hosted
5. [Submit your driver to Cool Solutions](https://coolsolutions.venafi.com) (Venafi's managed GitLab instance)

   

{% hint style="info" %}
You will need a [Venafi user account](https://success.venafi.com) in order to access.
{% endhint %}

6. Complete the Marketplace Listing Questionnaire

## Adaptable Driver Types

{% tabs %}
{% tab title="Adaptable CA" %}
Choose this if you are building a solution between Certificate Manager Self-Hosted and a Machine Identity ***Producer***, like a Certificate Authority or Managed PKI.

[Adaptable CA Full Documentation](https://docs.venafi.com/Docs/current/TopNav/Content/Drivers/cco-drivers-AdaptableCA-Overview.php)
{% endtab %}
{% tab title="Adaptable App" %}
Choose this if you are building a solution between Certificate Manager Self-Hosted and a Machine Identity ***Consumer***, like an application server, network device, WAF, etc.

[Adaptable Application Full Documentation](https://docs.venafi.com/Docs/current/TopNav/Content/Drivers/cco-drivers-AdaptableApp-Overview.php)
{% endtab %}
{% tab title="Adaptable Log" %}
Choose this if you are building a solution that will be used to perform virtually any programmatic task in response to the logging of a Certificate Manager Self-Hosted event.

[Adaptable Log Full Documentation](https://docs.venafi.com/Docs/current/TopNav/Content/Logging/c-logging-AdaptableChannel-config-tpp.php)
{% endtab %}
{% tab title="Adaptable Workflow" %}
Choose this if you are building a solution with the goal of further customizing Certificate Manager Self-Hosted's native approval workflows.

[Adaptable Workflow Full Documentation](https://docs.venafi.com/Docs/current/TopNav/Content/Workflow/c-workflow-adaptable-workfow-overview.php)
{% endtab %}
{% tab title="Adaptable Bulk Provisioning" %}
This use case is similar to the "Adaptable App."
The main difference is "Bulk Provisioning" was designed to provision *many* machine identities to a target using as few API calls as possible.
Choose this if you are building a solution between Certificate Manager Self-Hosted and a Machine Identity ***Consumer***, like a NGFW, traffic inspection device, or something else that needs many certificates with few connections to the target device.

[Adaptable Bulk Provisioning Full Documentation](https://docs.venafi.com/Docs/current/TopNav/Content/Provision/c-Provision-BulkProvisioning-about.php)
{% endtab %}
{% endtabs %}
