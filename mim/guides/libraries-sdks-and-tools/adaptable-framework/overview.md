---
description: "Guidelines and expected behaviors shared across all Adaptable Framework driver types (CA, Application, Log, Workflow) for Certificate Manager Self-Hosted."
---

# Adaptable Framework overview

Consider the following guidelines and expected behaviors, which apply generally to all types of Adaptable Framework drivers (CA, Application, Log, Workflow, etc.).

* Drivers rely on `System.Management.Automation` in **.NET** to invoke PowerShell functions inside a locally hosted script
* PowerShell functions are responsible for ensuring that data meets the requirements of the integration point
* All functions (except where noted) must be present in the script, but they are optional from a logic standpoint.

**[Download PDF](https://mim.pan.dev/assets/files/overview-adaptable-framework-51f1f56e84ec2678b0af81c1002b4164.pdf)** - Downloadable version of this overview documentation.

## Hash Tables

Certificate Manager Self-Hosted passes variables to (and receives them from) PowerShell functions in the form of hash tables, which are generally easier to work with and allow for the addition of variables without changing the function definition.

* A general hash table, `$General`, which includes a common set of data available from Certificate Manager Self-Hosted, is passed to all the functions
* A specific hash table, `$Specific`, which includes data that is applicable only to the specific function, is passed to some functions that require additional data
* All functions must return a single hash table that includes a result along with any other variables that the function is required to return - check the documentation for the function in question to see what is expected in the return

## Naming Conventions

To avoid collisions, you should adopt a standard naming convention that will be used when creating objects (certificates, devices, applications) in Certificate Manager Self-Hosted.
Collisions can occur when the name you define already exists in the inventory.
One option to avoid collisions is to use the same prefix or suffix, and then add something unique to the name.

Suppose your driver connects to a **device object** via API and imports all the machine identities currently in use on the device.
In addition to the certificates themselves being imported, a unique **application object** must be created as well, which will contain all the metadata (port, partition, profile, configuration options, etc.) needed for Certificate Manager Self-Hosted to automatically provision that certificate during a renewal.

{% hint style="info" %}
When creating new PowerShell scripts for use with adaptable drivers, keep in mind that the file name is used to identify your script from within the associated object (and within the policy for the Adaptable Application driver) in Certificate Manager Self-Hosted.
Using logical names can help you and other administrators recognize the purpose and intent of each script.
{% endhint %}

## Credentials & Authentication

**Credential objects** store the credentials Certificate Manager Self-Hosted uses to authenticate with devices, applications, CAs, and other systems in a user's infrastructure.
The stored credential may be a password, a username and password, a certificate, a file paired with a password, or a private key.
Certificate Manager Self-Hosted requires these credentials so it can manage the certificates associated with these devices, applications, and CAs.

Credential objects provide an innovative way to centrally manage and share your system credentials.
Each credential object can be associated with a single device or application, or it can be shared by multiple objects.

After you create your system's credential objects, you do not have to repeat the credential configuration for each device or application.
You simply reference the existing credential object.
If the credential changes—for example, an organization might change username and password credentials every 90 days—you merely update the single credential object to give Certificate Manager Self-Hosted access to all associated devices and applications.

* Reuse credential objects wherever standardization is possible to avoid creating extraneous objects.
* Recommend assigning credentials to a Policy folder that contains multiple devices. The policy credentials allow multiple devices to use the same credential.

## Certificate "Installations"

Within a customer's environment, there may be circumstances that require the same certificate to be installed in multiple locations (high-availability, load balancing, traffic inspection, etc.).
If that is the case, Certificate Manager Self-Hosted must be made aware of each location.
This ensures there are no blind spots for the Security or PKI team, and also provides Certificate Manager Self-Hosted the information necessary to automatically provision and activate that certificate during future renewal operations.

{% hint style="danger" %}
**Possible Outage!**

If your application supports multiple installations of the same certificate, it is **critical** that **ALL** those locations are reported back to Certificate Manager Self-Hosted.
{% endhint %}

## Data Validation

You should implement effective data validation in order to catch errors in the script:

* Check values for validity that are being passed into functions
* Check values for validity before passing data back to Certificate Manager Self-Hosted

## Logging

Generally, Adaptable Framework scripts don't need to do any logging unless it's for temporary, debugging purposes.
The Adaptable drivers are logging to the standard Certificate Manager Self-Hosted logging channel when they call various PowerShell functions.

Beginning in v19.3, developers can toggle debug logging for individual Adaptable drivers.
This sets a `$DEBUG_FILE` global variable in the Adaptable driver.
If toggled on, the script should be logging – If toggled off, it shouldn't.

The `$DEBUG_FILE` variable gets set automatically to a suggested file path on the Certificate Manager Self-Hosted server for the script to write logs to, using a unique identifier.
This is to avoid issues if there are multiple instances trying to write data to the same file.

The resulting log file appears in the `<Venafi Home>\Logs` directory by default. (e.g. `C:\Program Files\Venafi\Logs`)

{% hint style="info" %}
**Permanent Logs**

If additional, permanent logs are needed, use Write-EventLog to capture important logging and debug information to the Windows Event Log
{% endhint %}

### Error Handling

**PowerShell functions must not return errors;** rather, they must throw exceptions in the same way that actual PowerShell errors do.
Adaptable drivers treat exceptions thrown by a PowerShell function as a fatal error and then halt processing.

{% hint style="danger" %}
Thrown exceptions are handled as unexpected. If there is an error, we recommended you use `Result="Failure"` and pass the error description in the `Error=""` parameter.

Please write effective error messages that tell users what went wrong and how to fix the issue.
{% endhint %}
