Topics: [Index](../../_tags/index.md) [Security](../../_tags/security.md)

<a id="security"></a>

# Security on Ubuntu

There are many steps you can take to strengthen the security posture of your system. In this section you will find explanations of various concepts related to security.

While a fresh Ubuntu installation is usually safe for immediate use, there are some additional steps you can take to introduce a layered approach to your system’s security. If you are new to Ubuntu, you may want to refer to our [Introduction to security](https://ubuntu.com/server/docs/explanation/intro-to/security/#introduction-to-security) first for a general overview.

## General configuration

* [Introduction to security](https://ubuntu.com/server/docs/explanation/intro-to/security/#introduction-to-security) for a high-level overview of security in Ubuntu
* [Security suggestions](../../explanation/security/security-suggestions.md#security-suggestions) provides general recommendations for any Ubuntu system, from straightforward setups to more advanced and complex systems
* [Users and groups management](user-management.md#user-management) for setting up user accounts, permissions and password policies
* [Firewalls](firewalls.md#firewalls) are recommended for network security
* [AppArmor](apparmor.md#apparmor) limits permissions and access for the software running on your system
* [Console security](console-security.md#console-security) for an additional physical security barrier

## Certificates

Digital certificates establish trust and enable encrypted connections. Learn how to obtain, install and manage TLS certificates.

* [Certificates](certificates/index.md)

## Secure Shell

* [OpenSSH](ssh/index.md)

The Secure Shell (SSH) cryptographic protocol that provides secure channels on an unsecured network. In Ubuntu, OpenSSH is the most commonly used implementation of SSH. It provides a suite of utilities for encrypting data transfers and can also be used for remote login and authentication.

## DNSSEC

The DNS Security Extensions (DNSSEC) add authentication to DNS, protecting against forged or tampered responses.

* [DNSSEC](dnssec/index.md)

## Virtual Private Network (VPN)

Virtual Private Networks (VPNs) provide encrypted, secure access to a network. Ubuntu supports popular options such as OpenVPN and WireGuard.

* [VPNs](vpns/index.md)

## Cryptography

* [Our cryptography section](https://ubuntu.com/server/docs/explanation/cryptography/#explanation-cryptography) explains in detail about the different cryptographic libraries and configurations you might encounter.
