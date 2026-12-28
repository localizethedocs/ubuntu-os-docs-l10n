Topics: [Index](../../../_tags/index.md) [Windows](../../../_tags/windows.md)

<a id="how-to-samba"></a>

# Samba

A Samba server can be deployed as a full Active Directory Domain Controller (Samba AD/DC), providing authentication to domain users – whether Linux or Windows.

## Introduction to Samba

If you are new to Samba, start with our overview of what it is and what it can do.

## With Active Directory

Set up Samba as an Active Directory domain controller, or join an existing AD domain.

* [Set up a Samba AD Domain Controller](provision-samba-ad-controller.md)
* [Join an Active Directory domain](member-server-in-an-ad-domain.md)

## Set up sharing services

Samba can be configured as a file server or print server, to share files and printers with Windows clients.

* [Set up a file server](file-server.md)
* [Set up a print server](print-server.md)

## Access controls

Control access to Samba shares, including share permissions, AppArmor profiles and mounting CIFS shares permanently.

* [Share access controls](share-access-controls.md)
* [Create AppArmor profile](apparmor-profile.md)
* [Mount CIFS shares permanently](mount-cifs-shares-permanently.md)

## Legacy options

These options are now deprecated, but still available.

* [NT4 domain controller](nt4-domain-controller-legacy.md)
* [OpenLDAP backend](openldap-backend-legacy.md)

## See also

* Explanation: [Introduction to Samba](https://ubuntu.com/server/docs/explanation/intro-to/samba/#introduction-to-samba)
