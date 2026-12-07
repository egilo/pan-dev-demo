---
description: "Use the Adaptable Framework to build PowerShell drivers that integrate Certificate Manager Self-Hosted with application platforms and certificate authorities."
---

# Adaptable Framework

Adaptable Drivers provide a quick, easy framework to build solutions, primarily with target **application platforms** (web servers, network devices, application firewalls, etc.) and **CAs** (certificate authorities), but also to support flexible workflow and logging needs for unique environments or use cases.

It will likely become clear over the next few pages which specific Adaptable Framework type is applicable to your use case.

Each adaptable drivers provides a common set of variables required by the majority of applicable use cases that are supported by Certificate Manager Self-Hosted natively, including things like the hostname/IP of the target application device or cloud service, as well as the necessary credentials to make the connection to the target.
This data can be referenced/retrieved from Certificate Manager Self-Hosted by using hash tables included in each function in the Adaptable Driver - more on this later.

Some Adaptable Drivers also let you define additional text fields, yes/no (boolean) fields, and an additional password credential field, which you can then use to elicit different behaviors or to pass additional data to the system or service to which you are building a solution.
Each type of Adaptable Driver will have slightly different options for customization.
These will be described in more detail in the complete documentation after you've selected which type of Adaptable Driver you will be writing.

Adaptable drivers depend on a Microsoft PowerShell script hosted on each Certificate Manager Self-Hosted server to execute functions corresponding to standard certificate lifecycle stages or TLS Protect Datacenter events.

{% hint style="info" %}
To work effectively with any Certificate Manager Self-Hosted adaptable solution, you must have some working knowledge of PowerShell scripting, or you must have equivalent experience with a scripting language similar to PowerShell.
{% endhint %}
