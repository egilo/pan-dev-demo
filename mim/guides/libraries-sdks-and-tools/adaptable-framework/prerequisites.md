---
description: "What to prepare before writing an Adaptable Driver for Certificate Manager Self-Hosted."
---

# Prerequisites

Before you begin writing an Adaptable Driver, there are a few important things to consider.

{% hint style="info" %}
Adaptable Drivers support Certificate Manager Self-Hosted only. To build an integration for Certificate Manager SaaS, see the connector framework documentation for [Machine Connectors](../machine-framework.md) and [CA Connectors](../ca-framework.md).
{% endhint %}

## Environment Dependencies

Since the Adaptable Framework is based on PowerShell, you'll need a Windows machine with the following:

* Windows PowerShell 5.1

{% hint style="warning" %}
PowerShell 7 is not yet supported by Certificate Manager Self-Hosted
{% endhint %}

* .NET 4.7.2 or later

{% hint style="info" %}
**TLS 1.3**

If your product does not support TLS 1.3, you will need to add the following code to your Adaptable script in order for it to work with Certificate Manager Self-Hosted.

```text
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls -bor [Net.SecurityProtocolType]::Tls11 -bor [Net.SecurityProtocolType]::Tls12
```

{% endhint %}

### Other Considerations

In most cases, any information required by both Certificate Manager Self-Hosted and the target integrated solution can be passed to and from Certificate Manager Self-Hosted through the Adaptable Driver script and the existing functions contained therein.
That said, there are certain scenarios which require interacting *directly* with the API.

#### Calling Certificate Manager Self-Hosted APIs from Adaptable Drivers

If your Adaptable Driver requires access to the Certificate Manager Self-Hosted API, you'll need to do the following:

* Create an API Application Integration that's specific to your script. This is a required step in which you register your application with Certificate Manager Self-Hosted. For more information, see [Integrating other systems with CyberArk products](https://docs.venafi.com/Docs/current/TopNav/Content/API-ApplicationIntegration/t-APIAppIntegrations-creating.php).

{% hint style="success" %}
**Best Practice**

When creating your API Application Integration for use with OAuth, consider the following best practice settings. Under Access Limits in the Create Application Integration panel, select these options:

* Set **Grant** and **token expiration** to `Configure`
* Set **Grant Expiration Period** to `1 day`
* Set **Token Refresh** to `Disabled`
{% endhint %}

* If you don't already have one, create a Username credential that has been associated with a service account that has permissions to the API application. See [Creating user name or password credentials](https://docs.venafi.com/Docs/current/TopNav/Content/Credentials/t-Credentials-Username-Password-creating.php).

Unique use cases like this one should be rare, but occasionally do present themselves and require additional consideration.
