---
myst:
  html_meta:
    description: Security concepts and best practices for Ubuntu Server including authentication, cryptography, VPNs, and system hardening strategies.
---

```{tags}
Index,
Security
```

(security)=
# Security on Ubuntu

There are many steps you can take to strengthen the security posture of your system. In this section you will find explanations of various concepts related to security.

While a fresh Ubuntu installation is usually safe for immediate use, there are some additional steps you can take to introduce a layered approach to your system's security. If you are new to Ubuntu, you may want to refer to our {ref}`Introduction to security <introduction-to-security>` first for a general overview.

## General configuration

:::{toctree}
:titlesonly:
:hidden:

user-management
firewalls
apparmor
console-security
:::

* {ref}`Introduction to security <introduction-to-security>` for a high-level overview of security in Ubuntu
* {ref}`security-suggestions` provides general recommendations for any Ubuntu system, from straightforward setups to more advanced and complex systems
* {ref}`Users and groups management <user-management>` for setting up user accounts, permissions and password policies
* {ref}`Firewalls <firewalls>` are recommended for network security
* {ref}`AppArmor <apparmor>` limits permissions and access for the software running on your system
* {ref}`Console security <console-security>` for an additional physical security barrier


## Certificates

Digital certificates establish trust and enable encrypted connections. Learn how to obtain, install and manage TLS certificates.

:::{toctree}
:maxdepth: 1

certificates/index
:::


## Secure Shell

:::{toctree}
:maxdepth: 1

ssh/index
:::

The Secure Shell (SSH) cryptographic protocol that provides secure channels on an unsecured network. In Ubuntu, OpenSSH is the most commonly used implementation of SSH. It provides a suite of utilities for encrypting data transfers and can also be used for remote login and authentication.

## DNSSEC

The DNS Security Extensions (DNSSEC) add authentication to DNS, protecting against forged or tampered responses.

:::{toctree}
:maxdepth: 1

dnssec/index
:::

## Virtual Private Network (VPN)

Virtual Private Networks (VPNs) provide encrypted, secure access to a network. Ubuntu supports popular options such as OpenVPN and WireGuard.

:::{toctree}
:maxdepth: 1

vpns/index
:::

## Cryptography

* {ref}`Our cryptography section <explanation-cryptography>` explains in detail about the different cryptographic libraries and configurations you might encounter.
