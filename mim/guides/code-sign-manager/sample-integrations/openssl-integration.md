---
description: "Configure the OpenSSL PKCS#11 engine to sign with a Signing Key managed in Next-Gen Trust Security through the Code Sign Client."
---

# Integrating with OpenSSL

## Overview

OpenSSL can be extended using an **engine**, which acts as a plugin to allow OpenSSL to communicate with external cryptographic hardware or services. This guide shows you how to configure the `pkcs11` engine to connect OpenSSL with Next-Gen Trust Security (NGTS).

By following these steps, you can use standard OpenSSL commands to perform signing operations using keys that are securely managed by the code signing service.

## Before you begin

Before proceeding, ensure the following prerequisites are met:

* **OpenSSL is installed** — You must have a standard OpenSSL installation on your system.
* **The Code Sign Client is installed** — This provides the core PKCS#11 library that the engine uses.
* **The PKCS#11 engine is installed** — This engine is the bridge between OpenSSL and the PKCS#11 standard. On Red Hat-based systems like CentOS, you may need to install it from the EPEL repository.
  * **On CentOS 7 / Red Hat 7:**

    

```bash
sudo yum install epel-release
sudo yum install openssl-pkcs11
```

  * **On CentOS 8 / Red Hat 8:** `openssl-pkcs11` is part of the base OS.

## How do I get started?

If you are using the portable package (`.zip`), add the client's `bin` and `lib` directories (Linux/macOS) or `bin` and `PKCS11` directories (Windows) to your session's `PATH`. This ensures the PKCS#11 library dependencies are discoverable.

For Windows CMD (example):

```text
set PATH=%PATH%;C:\path\to\codesign-client\bin;C:\path\to\codesign-client\PKCS11
```

For Linux/macOS (Bash/Zsh example):

```bash
export PATH=$PATH:/path/to/codesign-client/bin:/path/to/codesign-client/lib
```

The integration process involves two main steps:

1. **Configure the OpenSSL engine** — create your OpenSSL configuration file (`openssl.cnf`) to define and load the PKCS#11 engine.
2. **Perform signing operations** — use standard `openssl` commands with the `-engine pkcs11` flag.

## Step 1: Configure the OpenSSL engine

Create a new OpenSSL configuration file (for example, `openssl.cnf`) instead of modifying the system default. This file defines and loads the PKCS#11 engine.

```text
openssl_conf = openssl_def

[openssl_def]
engines = engine_section

[engine_section]
pkcs11 = pkcs11_section

[pkcs11_section]
dynamic_path = /usr/lib/engines/engine_pkcs11.so
engine_id = pkcs11

MODULE_PATH = <path-to-pkcs11-library>
PIN = none
default_algorithms = ALL
init = 1
```

In the configuration above, set `MODULE_PATH` to the PKCS#11 library path for your operating system:

* **Linux:** `/opt/venafi/codesign/lib/venafipkcs11.so`
* **macOS:** `/usr/local/lib/venafipkcs11.so`
* **Windows:** `C:\Program Files\Venafi CodeSign Protect\PKCS11\VenafiPKCS11.dll`

**Troubleshooting:** If you see `Invalid engine "pkcs11"`, ensure:

* The PKCS#11 engine is installed (run `openssl engine pkcs11` to confirm the engine is available).
* The dynamic path in your config file points to the correct engine library (for example, `/usr/lib/engines-1.1/engine_pkcs11.so` on Linux).

## Step 2: Perform signing operations

> **Important:** OpenSSL PKCS#11 integration is not supported on Windows with the Code Sign Client. Do not attempt manual installation of third-party PKCS#11 engines. The base version of OpenSSL for Windows does not include a PKCS#11 engine loader.

There are two formats available to identify which key to use:

**Old OpenSSL format**

* Slot identifier: `slot_#` (this is `0` most of the time)
* Label identifier: `label_<label>`
* Example: `slot_0-label_Sample-Development-Environment`

**RFC 7512 format**

* Mechanism: in this case `pkcs11`
* Object: the object name (in this case the label) of the key you want to work with
* Example: `pkcs11:object=Sample-Development-Environment`

The examples below use the RFC 7512 format.

> The command examples below use the backslash (`\`) as the line-continuation character, which is valid for Linux and macOS clients. On Windows, use the caret (`^`) instead.

Use the private key to sign:

```bash
OPENSSL_CONF=./openssl.cnf openssl dgst \
-engine pkcs11 \
-sign "pkcs11:object=Sample-Development-Environment" \
-keyform engine \
-sha256 \
-out test.signed.ossl test
```

Obtain the public key:

```bash
pkcs11config getpublickey \
-label sample-development-environment \
-file sample-development-environment.pub
```

Verify the signature with the public key:

```bash
openssl dgst \
-verify sample-development-environment.pub \
-sha256 \
-signature test.signed.ossl test
```

Verify the signature with the private key:

```bash
OPENSSL_CONF=./openssl.cnf openssl dgst \
-engine pkcs11 \
-prverify "pkcs11:object=Sample-Development-Environment" \
-keyform engine \
-signature test.signed.ossl test
```
