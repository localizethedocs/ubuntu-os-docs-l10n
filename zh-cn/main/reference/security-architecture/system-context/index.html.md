<a id="system-context"></a>

# System context and external trust boundaries

An Ubuntu system interacts with two kinds of external entities:

* **Untrusted entities**, such as users, network peers, and attached devices, can send arbitrary input to the system.
* **External infrastructure services**, such as the Ubuntu archive, provide content that the system depends on.

Ubuntu does not trust the transport to these services: it verifies the content it receives from them with cryptographic signatures.

The diagrams on this page follow the
[diagram conventions](index.md#security-architecture-legend). To go to the
explanation of a box, select the box in the diagram.

Other pages describe further elements of this diagram. See [Network to userspace](network-userspace-kernel-boundaries.md#security-architecture-network-boundary), [Userspace](defense-in-depth-layers.md#security-architecture-layer-userspace), [Privilege elevation and authentication](network-userspace-kernel-boundaries.md#security-architecture-privilege-boundary), and [Data at rest and key protection](kernel-hardware-boundary.md#security-architecture-data-at-rest).

The following sections describe the entities and the data flows that cross
the system boundary.

<a id="security-architecture-users"></a>

## Users and administrators

Users and administrators reach the system through network-facing services,
such as , or through a local console. Network-facing services
hand credentials to privileged components, such as Pluggable Authentication
Modules (PAM), to authenticate users. See [OpenSSH server](../../how-to/security/ssh/openssh-server.md#openssh-server) and
[User management](../../how-to/security/user-management.md#user-management).

<a id="security-architecture-network-peers"></a>

## Untrusted network peers

Network peers can send arbitrary traffic, which the kernel network stack
handles before it reaches a service. Firewall rules, if you configure them,
filter this traffic in the kernel. A default installation follows a
[no open ports](https://documentation.ubuntu.com/security/security-features/network/open-ports/)
policy, so only explicitly installed services listen on the network. Network
configuration received from a Dynamic Host Configuration Protocol (DHCP)
server is also untrusted input.

<a id="security-architecture-removable-media"></a>

## Removable media and peripherals

Removable media and peripherals attach directly to privileged components: the
kernel and `udev` handle every new device. Data on removable media is
untrusted, even when a trusted local user mounts it.

<a id="security-architecture-archive"></a>

## Ubuntu archive and mirrors

APT verifies packages against signed archive metadata, so mirrors and proxies
do not need to be trusted. See
[Ubuntu archive integrity verification](https://documentation.ubuntu.com/security/software-integrity/archive-verification/).

<a id="security-architecture-snap-store"></a>

## Snap Store

`snapd` verifies each snap against assertions signed by the store before it
installs the snap. Once installed, a strictly confined snap runs with
AppArmor, seccomp, device cgroup, and mount namespace restrictions that
`snapd` sets up for it. See
[snap confinement](https://documentation.ubuntu.com/security/security-features/privilege-restriction/snap-confinement/).

<a id="security-architecture-lvfs"></a>

## Linux Vendor Firmware Service (LVFS)

`fwupd` downloads firmware metadata and updates from the LVFS and verifies
their signatures before it applies an update.

<a id="security-architecture-infrastructure-services"></a>

## Time, name, and identity services

Ubuntu synchronizes time with `chrony`, which uses Network Time Security (NTS)
to authenticate Ubuntu’s time servers. DNS answers are not authenticated
unless you enable DNS Security Extensions (DNSSEC) validation. Identity
providers, such as LDAP, Kerberos, or Active Directory, are only used if you
configure them.

#### NOTE
Ubuntu 24.04 LTS synchronizes time with `systemd-timesyncd`, which does not
support NTS. Starting with Ubuntu 25.10, new installations use `chrony` with
NTS. See [About time synchronization](https://ubuntu.com/server/docs/explanation/networking/about-time-synchronisation/#about-time-synchronisation).

On Ubuntu Desktop, further data flows cross the boundary: the display server
receives input events from keyboards and pointing devices, wireless stacks
communicate with access points and Bluetooth devices, and desktop applications
open untrusted documents and web content.
