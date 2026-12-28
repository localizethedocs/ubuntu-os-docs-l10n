<a id="how-to"></a>

# How-to guides

These guides accompany you through the complete Ubuntu operations lifecycle.

## Installation

While the Ubuntu installation can be as simple as following the [guided tutorials](../tutorial/install-ubuntu/index.md#tutorial-install-ubuntu), many additional options are available.

Prepare for installation:

* [Create a bootable USB stick](installation/create-a-bootable-usb-stick.md#create-a-bootable-usb-stick)

Customize your installation:

* [Disk encryption](installation/disk-encryption/index.md#disk-encryption)
* [Install Ubuntu in a dual-boot setup](installation/dual-boot/index.md#dual-boot)

Follow alternative installation paths:

* [Automatic Ubuntu installation](installation/autoinstallation/index.md#autoinstallation)
* [Advanced installation](installation/advanced-installation/index.md#advanced-installation)

## Graphical interface

The Ubuntu Desktop graphical interface is designed for day-to-day tasks as well as advanced features.

* [Record the screen](graphical-interface/record-the-screen.md#record-the-screen)
* [Share your desktop remotely](graphical-interface/share-your-desktop-remotely.md#share-your-desktop-remotely)
* [Access a remote desktop](graphical-interface/access-a-remote-desktop.md#access-a-remote-desktop)
* [Start an application at login](graphical-interface/start-an-application-at-login.md#start-an-application-at-login)
* [Change the default terminal](graphical-interface/change-the-default-terminal.md#change-the-default-terminal)
* [GPU drivers](graphical-interface/gpu-drivers/index.md#gpu-drivers)
* [Common problems](graphical-interface/troubleshoot/index.md#desktop-troubleshooting)

## Accessibility

Accessibility features that help with various impairments are built into the Ubuntu Desktop interface.

* [Visual impairments](accessibility/visual-impairments/index.md#visual-impairments)
* [Hearing impairments](accessibility/hearing-impairments/index.md#hearing-impairments)
* [Mobility impairments](accessibility/mobility-impairments/index.md#mobility-impairments)

## Authentication

The system administrator can manage user accounts and configure how they log in.

* [Smart card authentication](authentication/smart-card-authentication.md#smart-card-authentication)
* [Smart card authentication with SSH](authentication/smart-card-authentication-with-ssh.md#smart-card-authentication-with-ssh)
* [Log in using a smart card](authentication/log-in-using-a-smart-card.md#log-in-using-a-smart-card)
* [Enable smart cards in snapped browsers](authentication/enable-smart-cards-in-snapped-browsers.md#enable-smart-cards-in-snapped-browsers)

## Software

Applications and other software for Ubuntu are available from official sources and third-party add-ons.

* [Software packages](software/packages/index.md#packages)
* [Configuring your software](software/configuration-and-sources/index.md#configuration-and-sources)
* [Software updates in Ubuntu](software/updates/index.md#software-updates)

## System management

Certain core components that manage the system are common to every Ubuntu installation.

* [The boot process](system-management/boot-process/index.md#boot-process)
* [Process management](system-management/process-management.md#process-management)
* [System services](system-management/system-services/index.md#system-services)
* [Ubuntu releases and support](system-management/releases-and-support/index.md#releases-and-support)
* [System utilities](system-management/system-utilities/index.md#system-utilities)

## Storage

Ubuntu has various options for managing data and storage: from logical volume management (LVM) to networked storage with iSCSI.

* [How to manage logical volumes](storage/manage-logical-volumes.md#manage-logical-volumes)
* [iSCSI initiator (or client)](storage/iscsi-initiator-or-client.md#iscsi-initiator-or-client)
* [Backups and version control](storage/backups/index.md#backups-and-version-control)
* [Databases](storage/databases/index.md#databases)

## Networking

Networking is configured using Netplan or graphical tools on Ubuntu.

* [Network sharing](networking/sharing/index.md#network-sharing)
* [Time](networking/time/index.md#time)
* [DHCP](networking/dhcp/index.md#dhcp)
* [Network tools](networking/network-tools/index.md#network-tools)

## Servers

Ubuntu Server is often used to host network services.

* [Mail services](servers/mail-services/index.md#mail-services)
* [Web services](servers/web-services/index.md#explanation-web-services)

## Virtualization and containers

Virtualization lets you run multiple isolated systems on a single machine. Containers are a lightweight alternative to classic virtualization.

* [Virtual machines](virtualization/virtual-machines/index.md#virtual-machines)
* [Containers](virtualization/containers/index.md#how-to-containers)
* [Virtual machine tooling](virtualization/vm-tooling/index.md#vm-tooling)
* [GPU virtualisation with QEMU/KVM](virtualization/gpu-virtualization-with-qemu-kvm.md#gpu-virtualization-with-qemu-kvm)

## Security

While a fresh Ubuntu installation is usually safe for immediate use, there are some additional steps you can take to introduce a layered approach to your system’s security.

* [User management](security/user-management.md#user-management)
* [Firewall](security/firewalls.md#firewalls)
* [AppArmor](security/apparmor.md#apparmor)
* [Console security](security/console-security.md#console-security)
* [Certificates](security/certificates/index.md#certificates)
* [OpenSSH](security/ssh/index.md#openssh)
* [DNSSEC](security/dnssec/index.md#dnssec)
* [VPNs](security/vpns/index.md#vpns)

## Performance

Getting the best performance from your system means understanding how it behaves, tuning it for your particular workload, and diagnosing issues when they arise.

* [Observability](performance/observability/index.md#how-to-observability)
* [Debugging](performance/debugging/index.md#how-to-debugging)

## Windows integration

Ubuntu can be integrated with Microsoft Windows environments.

* [How to set up Ubuntu on Hyper-V](windows-integration/ubuntu-on-hyper-v.md#ubuntu-on-hyper-v)
* [Active Directory integration](windows-integration/active-directory/index.md#active-directory-integration)
* [Samba](windows-integration/samba/index.md#how-to-samba)

## Enterprise identity management

Enterprise environments often centralize user accounts and authentication.

* [OpenLDAP](identity-management/openldap/index.md#how-to-openldap)
* [Kerberos](identity-management/kerberos/index.md#how-to-kerberos)
* [Network user authentication with SSSD](identity-management/sssd/index.md#network-user-authentication-with-sssd)

## High Availability

High Availability is a way to ensure minimal downtime if and when system failures occur by using redundancy, failover and load balancing to keep services running.

* [Distributed Replicated Block Device (DRBD)](high-availability/install-drbd.md#install-drbd)
