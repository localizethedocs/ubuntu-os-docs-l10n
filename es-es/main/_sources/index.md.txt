# Ubuntu operating system documentation

Ubuntu is an open-source operating system powering millions of PCs, laptops and servers around the world.

:::{important}
We appreciate your patience as we bring together the Ubuntu Operating System documentation, which is still under construction. The documentation was most recently synced with the [Ubuntu Desktop](https://ubuntu.com/desktop/docs/en/latest/) and [Ubuntu Server](https://ubuntu.com/server/docs/) docs between 9th and 11th December 2026 and the contents are now up-to-date and accurate.

Your feedback is valuable to us. If you find any issues while looking around this documentation, please use the "Give feedback" button above to file an issue and bring it to our attention. We look forward to hearing from you!
:::

:::{toctree}
:hidden:
:titlesonly:

Tutorials </tutorial/index>
How-to </how-to/index>
Reference </reference/index>
Explanation </explanation/index>
:::

:::{toctree}
:hidden:
:titlesonly:

glossary
Contributing </contributing/index>
:::

<!--
:::{toctree}
:caption: Content by topics
:hidden:
:titlesonly:
:titlesonly:
_tags/tagsindex
:::
-->

## In this documentation

<!--
Point of entry
---------------->

### Try Ubuntu

* **{ref}`The Ubuntu live system <try-ubuntu-desktop>`** enables you to run Ubuntu on your existing system without installing anything.

### Installation

* **Basic installation:** <!-- TODO: {ref}`Overview of options -->
  {ref}`create-a-bootable-usb-stick` •
  {ref}`install-ubuntu-desktop` •
  {ref}`install-ubuntu-server` •
  {ref}`attach-your-ubuntu-pro-subscription` •
  {ref}`system-requirements`
* **Disk encryption:**
  {ref}`hardware-backed-disk-encryption` •
  {ref}`encrypt-your-disk-with-tpm` •
  {ref}`configure-hardware-backed-disk-encryption` •
  {ref}`hardware-backed-disk-encryption-requirements` •
  {ref}`recover-data-from-hardware-backed-disk-encryption` •
  {ref}`tpm-backed-luks-decryption-with-clevis`
* **Dual-booting:**
  {ref}`BitLocker and Windows <bitlocker-during-ubuntu-installation>` •
  {ref}`Turn off BitLocker <turn-off-bitlocker-in-windows>` •
  {ref}`Intel RST <intel-rst-during-ubuntu-installation>` •
  {ref}`Reconfigure Windows to use AHCI <reconfigure-windows-to-use-ahci>`


<!--
#### Installation styles

TODO:
* **Installation styles:** overview
-->

#### Automatic installation options

<!--
TODO: placeholder for Subiquity docs
-->
* **Introduction:**
  [Introduction to Automated Server installer](https://canonical-subiquity.readthedocs-hosted.com/en/latest/intro-to-autoinstall.html)
* **Quickstart:**
  [Autoinstall quickstart](https://canonical-subiquity.readthedocs-hosted.com/en/latest/howto/autoinstall-quickstart.html) •
  [Autoinstall quickstart on s390x](https://canonical-subiquity.readthedocs-hosted.com/en/latest/howto/autoinstall-quickstart-s390x.html)

#### Advanced installation

<!--
TODO:
* **Netboot: overview •
-->

* **AMD:**
  {ref}`amd64 netboot install <how-to-netboot-the-server-installer-on-amd64>`
* **ARM:**
  {ref}`arm64 netboot install <netboot-the-server-installer-via-uefi-pxe-on-arm-aarch64-arm64-and-x86-64-amd64>` •
  {ref}`choosing-between-the-arm64-and-arm64-largemem-installer-options`
* **ppc64el:**
  {ref}`ppc64el netboot install <netboot-the-live-server-installer-on-ibm-power-ppc64el-with-petitboot>` •
  {ref}`Virtual CD-ROM and Petitboot install on ppc64el <how-to-start-a-live-server-installation-on-ibm-power-ppc64el-with-a-virtual-cd-rom-and-petitboot>`
* **s390x:**
  {ref}`s390x install via z/VM <interactive-live-server-installation-on-ibm-z-vm-s390x>` •
  {ref}`Non-interactive IBM z/VM autoinstall (s390x) <non-interactive-ibm-z-vm-autoinstall-s390x>` •
  {ref}`s390x install via LPAR <interactive-live-server-installation-on-ibm-z-lpar-s390x>` •
  {ref}`Non-interactive IBM Z LPAR autoinstall (s390x) <non-interactive-ibm-z-lpar-autoinstall-s390x>`

<!--
This is the syntax with the sphinx-structured-toc extension and MyST. It isn't quite working yet, hence disabling for now.

:::{domain}
::::{slice} Basic installation
{doc}`installation/create-a-bootable-usb-stick`
{doc}`installation/install-ubuntu-desktop`
{doc}`installation/install-ubuntu-server`
{doc}`installation/attach-your-ubuntu-pro-subscription`
{doc}`installation/system-requirements`
::::
::::{slice} Disk encryption
{doc}`installation/disk-encryption/hardware-backed-disk-encryption`
{doc}`installation/disk-encryption/encrypt-your-disk-with-tpm`
{doc}`installation/disk-encryption/configure-hardware-backed-disk-encryption`
{doc}`installation/disk-encryption/hardware-backed-disk-encryption-requirements`
{doc}`installation/disk-encryption/recover-data-from-hardware-backed-disk-encryption`
{doc}`installation/disk-encryption/tpm-backed-luks-decryption-with-clevis`
::::
::::{slice} Dual-booting
{doc}`installation/dual-boot/bitlocker-during-ubuntu-installation`
{doc}`installation/dual-boot/turn-off-bitlocker-in-windows`
{doc}`Intel RST <installation/dual-boot/intel-rst-during-ubuntu-installation>`
{doc}`installation/dual-boot/reconfigure-windows-to-use-ahci`
::::
:::
-->


### Learn the command line

* **Getting started:**
  {ref}`welcome-to-the-terminal` •
  {ref}`why-we-use-the-terminal-on-linux` •
  {ref}`the-linux-command-line-for-beginners`
* **Going further:**
  {ref}`cli-in-depth` •
  {ref}`terminal-multiplexers` •
  {ref}`cli-cheatsheet`

<!-- TODO:
* Switching to Ubuntu from other systems: Windows • Macintosh • RedHat • etc
-->

<!--
Essential layers
------------------>

### Graphical interface

* **Introduction:**
  {ref}`about-ubuntu-desktop`
* **Desktop navigation:**
  {ref}`keyboard-navigation-shortcuts` •
  {ref}`what-is-the-menu-key`
* **Screen sharing and recording:**
  {ref}`record-the-screen` •
  {ref}`share-your-desktop-remotely` •
  {ref}`access-a-remote-desktop`
* **Configuration:**
  {ref}`start-an-application-at-login` •
  {ref}`change-the-default-terminal`
* **Troubleshooting:**
  {ref}`troubleshoot-bluetooth`

### Software management

* **Introduction:**
  {ref}`Managing software tutorial <managing-software>`
* **Packages:**
  {ref}`snap-and-deb-packages` •
  {ref}`package-management` •
  {ref}`install-an-application` •
  {ref}`Remove-an-application` •
  {ref}`report-a-bug`
* **Configuration and sources:**
  {ref}`config-managers` •
  {ref}`changing-package-files` •
  {ref}`add-a-software-repository` •
  {ref}`third-party-repository-usage`
* **Updates:**
  {ref}`automatic-updates` •
  {ref}`snapshot-service` •
  {ref}`about-apt-upgrade-and-phased-updates` •
  {ref}`advance-testing-of-updates-in-best-practice-server-deployments`
* **System releases and support:**
  {ref}`upgrade-ubuntu-desktop` •
  {ref}`upgrade-ubuntu-server` •
  {ref}`switch-between-an-lts-and-interim-release`
* **System utilities:**
  {ref}`sudo-rs` •
  {ref}`pam-motd` •
  {ref}`install-languages`
* **Drivers:**
  {ref}`install-nvidia-drivers`

### System management

* **Releases and support:**
  {ref}`upgrade-ubuntu-desktop` •
  {ref}`upgrade-ubuntu-server` •
  {ref}`switch-between-an-lts-and-interim-release`

* **Utilities:**
  {ref}`sudo-rs` •
  {ref}`pam-motd` •
  {ref}`install-languages`

* **Hardware:**
  {ref}`hardware-stack`

### Storage

* **Introduction:**
  {ref}`about-lvm` •
  {ref}`manage-logical-volumes` •
  {ref}`iscsi-initiator-or-client`
* **Multipath:**
  {ref}`intro-to-multipath` •
  {ref}`configuring-multipath` •
  {ref}`multipath-configuration-examples` •
  {ref}`common-multipath-tasks-and-procedures`
* **Databases:**
  {ref}`databases` •
  {ref}`install-mysql` •
  {ref}`install-postgresql`
* **Backups and version control:**
  {ref}`backups-and-version-control` •
  {ref}`install-bacula` •
  {ref}`install-rsnapshot` •
  {ref}`back-up-using-shell-scripts` •
  {ref}`install-etckeeper` •
  {ref}`install-gitolite`

### Networking

* **Introduction:**
  {ref}`intro-to-networking` •
  {ref}`networking-key-concepts` •
  {ref}`about-netplan` •
  {ref}`configuring-networks`
* **Network tools:**
  {ref}`install-dns` •
  {ref}`dpdk-with-open-vswitch` •
  {ref}`install-doca-ofed` •
  {ref}`traffic-shaping-tc-cake` •
  {ref}`about-dpdk`
* **Sharing:**
  {ref}`ftp` •
  {ref}`cups-print-server` •
  {ref}`install-nfs`
* **DHCP:**
  {ref}`about-dhcp` •
  {ref}`install-isc-kea` •
  {ref}`install-isc-dhcp-server`
* **Time:**
  {ref}`about-time-synchronization` •
  {ref}`serve-ntp-with-chrony` •
  {ref}`chrony-client` •
  {ref}`timedatectl-and-timesyncd`

### Authentication

* **Smart cards:**
  {ref}`smart-card-authentication` •
  {ref}`smart-card-authentication-with-ssh` •
  {ref}`log-in-using-a-smart-card` •
  {ref}`enable-smart-cards-in-snapped-browsers`

<!--
Features
---------->

### Services

* **Web services:**
  {ref}`intro-to-web-services` •
  {ref}`about-web-servers` •
  {ref}`about-squid-proxy-servers` •
  {ref}`install-a-squid-server` •
  {ref}`install-apache2` •
  {ref}`configure-apache2-settings` •
  {ref}`use-apache2-modules` •
  {ref}`install-nginx` •
  {ref}`configure-nginx` •
  {ref}`use-nginx-modules` •
  {ref}`install-php` •
  {ref}`install-ruby-on-rails`
* **Mail services:**
  {ref}`mail-services` •
  {ref}`install-postfix` •
  {ref}`install-exim4` •
  {ref}`install-dovecot`

### Virtualization and containers in Ubuntu

* **Introduction:**
  {ref}`intro-to-virtualization`
* **Virtual machines:**
  {ref}`vm-tools-in-the-ubuntu-space` •
  {ref}`multipass` •
  {ref}`cloud-image-vms-with-uvtool` •
  {ref}`lxd` •
  {ref}`qemu` •
  {ref}`qemu-machine-types` •
  {ref}`live-migration` •
  {ref}`qemu-microvm` •
  {ref}`enable-nested-virtualization`
* **Containers:**
  {ref}`container-tools-in-the-ubuntu-space` •
  {ref}`lxd` •
  {ref}`docker-for-system-admins` •
  {ref}`docker-storage-networking-and-logging` •
  {ref}`about-rock-images` •
  {ref}`run-rocks-on-your-server`
* **VM tooling:**
  {ref}`sev-snp` •
  {ref}`intel-tdx` •
  {ref}`virt-hwe` •
  {ref}`libvirt` •
  {ref}`virtual-machine-manager` •
  {ref}`gpu-virtualization-with-qemu-kvm`

<!--
Resources and interfaces
-------------------------->

### Windows integration

* **Active Directory:**
  {ref}`intro-to-AD-integration` •
  {ref}`join-a-domain-with-winbind-preparation` •
  {ref}`choosing-an-integration-method` •
  {ref}`join-a-simple-domain-with-the-rid-backend` •
  {ref}`join-a-forest-with-the-rid-backend` •
  {ref}`join-a-forest-with-the-autorid-backend` •
  {ref}`security-identifiers-sids` •
  {ref}`identity-mapping-idmap-backends` •
  {ref}`the-rid-idmap-backend` •
  {ref}`the-autorid-idmap-backend`
* **Samba:**
  {ref}`intro-to-samba` •
  {ref}`provision-samba-ad-controller` •
  {ref}`member-server-in-an-ad-domain` •
  {ref}`samba-file-server` •
  {ref}`samba-print-server` •
  {ref}`share-access-controls` •
  {ref}`samba-apparmor-profile` •
  {ref}`mount-cifs-shares-permanently` •
  {ref}`nt4-domain-controller-legacy` •
  {ref}`openldap-backend-legacy`
* **Virtualization on Windows:**
  {ref}`ubuntu-on-hyper-v`

<!--
Quality
--------->

### Accessibility

#### Visual impairments

* **Blindness:**
  {ref}`get-started-with-the-screen-reader` •
  {ref}`read-screen-aloud` •
  {ref}`read-screen-in-braille` •
  {ref}`navigate-the-screen-using-the-screen-reader` •
  {ref}`read-documents-and-web-pages-using-the-screen-reader` •
  {ref}`add-dictionary-entries` •
  {ref}`orca-preferences` •
  {ref}`orca-structural-navigation-commands`  •
  {ref}`improve-screen-reader-usability`

* **Low vision:**
  {ref}`adjust-the-contrast` •
  {ref}`change-text-size-on-the-screen` •
  {ref}`magnify-a-screen-area` •
  {ref}`make-the-keyboard-cursor-blink`

#### Hearing impairments

* **Alerts:**
  {ref}`flash-the-screen-for-alert-sounds`

#### Mobility impairments

* **Mouse movement:**
  {ref}`adjust-the-speed-of-the-mouse-and-touchpad` •
  {ref}`click-and-move-the-mouse-pointer-using-the-keypad`

* **Clicking and dragging:**
  {ref}`adjust-the-double-click-speed` •
  {ref}`simulate-a-right-mouse-click` •
  {ref}`simulate-clicking-by-hovering`

* **Keyboard use:**
  {ref}`navigate-the-interface-using-the-keyboard` •
  {ref}`manage-repeated-key-presses` •
  {ref}`turn-on-bounce-keys` •
  {ref}`turn-on-slow-keys` •
  {ref}`turn-on-sticky-keys` •
  {ref}`use-an-on-screen-keyboard`

* **Development reference:**
  {ref}`accessibility-stack` •
  {ref}`at-spi-dbus-xml-interfaces`

### Security

* **Introduction:**
  {ref}`intro-to-security` •
  {ref}`security-suggestions` •
  {ref}`apparmor` •
  {ref}`firewalls` •
  {ref}`user-management` •
  {ref}`console-security`
* **SSH:**
  {ref}`openssh-server` •
  {ref}`openssh-crypto-configuration` •
  {ref}`two-factor-authentication-with-totp-or-hotp` •
  {ref}`two-factor-authentication-with-u2f-or-fido`
* **VPNs:**
  {ref}`openvpn-client-implementations` •
  {ref}`install-openvpn`
* **WireGuard VPN:**
  {ref}`intro-to-wireguard-vpn` •
  {ref}`wireguard-vpn-peer-to-site` •
  {ref}`wireguard-vpn-peer-to-site-on-router` •
  {ref}`wireguard-on-an-internal-system` •
  {ref}`wireguard-vpn-site-to-site` •
  {ref}`vpn-as-the-default-gateway` •
  {ref}`common-tasks-in-wireguard-vpn` •
  {ref}`security-tips-for-wireguard-vpn` •
  {ref}`troubleshooting-wireguard-vpn`
* **Cryptography:**
  {ref}`intro-to-crypto-libraries` •
  {ref}`openssl` •
  {ref}`gnutls` •
  {ref}`network-security-services-nss` •
  {ref}`java-cryptography-configuration` •
  {ref}`troubleshooting-tls-ssl`
* **DNSSEC:**
  {ref}`dnssec` •
  {ref}`install-dnssec` •
  {ref}`bind-9-dnssec-cryptography-selection` •
  {ref}`dnssec-troubleshooting`
* **Certificates:**
  {ref}`certificates` •
  {ref}`obtain-tls-certificates` •
  {ref}`install-a-root-ca-certificate-in-the-trust-store`
* **Ubuntu's security architecture:**
  {ref}`security-architecture` •
  {ref}`defense-in-depth-layers` •
  {ref}`kernel-hardware-boundary` •
  {ref}`network-userspace-kernel-boundaries` •
  {ref}`system-context` •


### Performance

* **Optimization:**
  {ref}`profile-guided-optimization` •
  {ref}`hardware-locality-hwloc` •
  {ref}`cpu-power-states` •
  {ref}`the-cpupower-tool` •
  {ref}`tuned-profiles`
* **Observability:**
  {ref}`set-up-your-lma-stack` •
  {ref}`install-logwatch` •
  {ref}`install-munin` •
  {ref}`install-nagios` •
  {ref}`use-nagios-with-munin`
* **Debugging:**
  {ref}`about-debuginfod` •
  {ref}`debug-symbol-packages` •
  {ref}`kernel-crash-dump` •
  {ref}`ebpf`

<!--
Lifecycle
Note: This section is excluded
----------->

<!--
Customer/industry use-case
---------------------------->

### Enterprise

#### Identity management

* **OpenLDAP:**
  {ref}`intro-to-openldap` •
  {ref}`install-openldap` •
  {ref}`ldap-access-control` •
  {ref}`ldap-replication` •
  {ref}`ldap-users-and-groups` •
  {ref}`ldap-and-tls` •
  {ref}`ldap-backup-and-restore` •
  {ref}`ldap-saslauthd-authentication-intro` •
  {ref}`ldap-saslauthd-kerberos` •
  {ref}`ldap-client`
* **Kerberos:**
  {ref}`intro-to-kerberos` •
  {ref}`install-a-kerberos-server` •
  {ref}`configure-service-principals` •
  {ref}`kerberos-encryption-types` •
  {ref}`set-up-secondary-kdc` •
  {ref}`basic-workstation-authentication` •
  {ref}`kerberos-with-openldap-backend`
* **Network user authentication:**
  {ref}`intro-to-sssd` •
  {ref}`sssd-with-active-directory` •
  {ref}`sssd-with-ldap` •
  {ref}`sssd-with-ldap-and-kerberos` •
  {ref}`troubleshooting-sssd`

#### Clouds

* **Cloud images:**
  {ref}`find-cloud-images` •
  {ref}`cloud-init`
* **OpenStack:**
  {ref}`about-openstack`

#### Clusters

* **High Availability:**
  {ref}`intro-to-high-availability` •
  {ref}`pacemaker-resource-agents` •
  {ref}`pacemaker-fence-agents` •
  {ref}`migrate-from-crmsh-to-pcs` •
  {ref}`install-drbd`


## How this documentation is organized

This documentation is divided into several subject areas, each covering a distinct aspect of Ubuntu. Within each area, content follows the [Diátaxis documentation structure](https://diataxis.fr/).

* **Tutorials** take you step-by-step through installing Ubuntu and exploring the user interface.
* **How-to guides** assume you have basic familiarity with Ubuntu. They cover various common tasks and specialized use cases.
* **References** provide cheat sheets, specifications and details on the Ubuntu architecture.
* **Explanations** include topic overviews, background and context and detailed discussion.


(project-and-community)=
## Project and community

The Ubuntu operating system is available in several versions, including [Ubuntu Desktop](https://ubuntu.com/desktop), [Ubuntu Server](https://ubuntu.com/server), [Ubuntu on WSL](https://ubuntu.com/wsl) and [Ubuntu Core](https://ubuntu.com/core). Each is tailored to a different audience. If you aren't sure which one to install, you're probably looking for Ubuntu Desktop.

As an open source project, Ubuntu warmly welcomes community projects, contributions, suggestions, fixes and constructive feedback.

### Get involved

* Get [community support](https://ubuntu.com/support/community-support)
* Join our [Discourse forum](https://discourse.ubuntu.com/) with spaces for [Ubuntu Desktop](https://discourse.ubuntu.com/c/project/desktop/) and [Ubuntu Server](https://discourse.ubuntu.com/c/project/server/17).
* Join our [online chat on Matrix](https://matrix.to/#/#community:ubuntu.com) with rooms for [Ubuntu Desktop](https://matrix.to/#/#desktop-dev:ubuntu.com) and [Ubuntu Server](https://matrix.to/#/#server:ubuntu.com).
* [Contribute to this documentation](https://github.com/ubuntu/ubuntu-os-documentation/blob/main/CONTRIBUTING.md)

### Releases

* {external:ref}`Release notes for Ubuntu 26.10 <ubuntu-26.10-release-notes>`
* {external:ref}`Release notes for Ubuntu 26.04 LTS <ubuntu-26.04-lts-release-notes>`
* {external:ref}`Release notes for Ubuntu 24.04 LTS <ubuntu-24.04-lts-release-notes>`

### Governance and policies

* [Code of conduct](https://ubuntu.com/community/code-of-conduct)

### Commercial support

Get a subscription for security fixes and compliance profiles with [Ubuntu Pro](https://ubuntu.com/pro).
