# Ubuntu operating system documentation

Ubuntu is an open-source operating system powering millions of PCs, laptops and servers around the world.

#### IMPORTANT
We appreciate your patience as we bring together the Ubuntu Operating System documentation, which is still under construction. The documentation was most recently synced with the [Ubuntu Desktop](https://ubuntu.com/desktop/docs/en/latest/) and [Ubuntu Server](https://ubuntu.com/server/docs/) docs between 9th and 11th December 2026 and the contents are now up-to-date and accurate.

Your feedback is valuable to us. If you find any issues while looking around this documentation, please use the “Give feedback” button above to file an issue and bring it to our attention. We look forward to hearing from you!

<!--
:::{toctree}
:caption: Content by topics
:hidden:
:titlesonly:
:titlesonly:
\_tags/tagsindex
:::
-->

## In this documentation

<!--
Point of entry
---------------->

### Try Ubuntu

* **[The Ubuntu live system](tutorial/try-ubuntu-desktop.md#try-ubuntu-desktop)** enables you to run Ubuntu on your existing system without installing anything.

### Installation

* **Basic installation:** <!-- TODO: {ref}\`Overview of options -->
  [Create a bootable USB stick](how-to/installation/create-a-bootable-usb-stick.md#create-a-bootable-usb-stick) •
  [Install Ubuntu Desktop](tutorial/install-ubuntu/install-ubuntu-desktop.md#install-ubuntu-desktop) •
  [Install Ubuntu Server](tutorial/install-ubuntu/install-ubuntu-server.md#install-ubuntu-server) •
  [Attach your Ubuntu Pro subscription](tutorial/install-ubuntu/attach-your-ubuntu-pro-subscription.md#attach-your-ubuntu-pro-subscription) •
  [System requirements](reference/hardware/system-requirements.md#system-requirements)
* **Disk encryption:**
  [Hardware-backed disk encryption](explanation/security/hardware-backed-disk-encryption.md#hardware-backed-disk-encryption) •
  [Encrypt your disk with TPM](how-to/installation/disk-encryption/encrypt-your-disk-with-tpm.md#encrypt-your-disk-with-tpm) •
  [Configure hardware-backed disk encryption](how-to/installation/disk-encryption/configure-hardware-backed-disk-encryption.md#configure-hardware-backed-disk-encryption) •
  [Hardware-backed disk encryption requirements](reference/storage/hardware-backed-disk-encryption-requirements.md#hardware-backed-disk-encryption-requirements) •
  [Recover data from hardware-backed disk encryption](how-to/installation/disk-encryption/recover-data-from-hardware-backed-disk-encryption.md#recover-data-from-hardware-backed-disk-encryption) •
  [TPM-based LUKS decryption with Clevis](how-to/installation/disk-encryption/tpm-backed-luks-decryption-with-clevis.md#tpm-backed-luks-decryption-with-clevis)
* **Dual-booting:**
  [BitLocker and Windows](reference/storage/bitlocker-during-ubuntu-installation.md#bitlocker-during-ubuntu-installation) •
  [Turn off BitLocker](how-to/installation/dual-boot/turn-off-bitlocker-in-windows.md#turn-off-bitlocker-in-windows) •
  [Intel RST](reference/storage/intel-rst-during-ubuntu-installation.md#intel-rst-during-ubuntu-installation) •
  [Reconfigure Windows to use AHCI](how-to/installation/dual-boot/reconfigure-windows-to-use-ahci.md#reconfigure-windows-to-use-ahci)

<!--
#### Installation styles

TODO:
\* \*\*Installation styles:\*\* overview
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
\* \*\*Netboot: overview •
-->
* **AMD:**
  [amd64 netboot install](how-to/installation/advanced-installation/how-to-netboot-the-server-installer-on-amd64.md#how-to-netboot-the-server-installer-on-amd64)
* **ARM:**
  [arm64 netboot install](how-to/installation/advanced-installation/netboot-the-server-installer-via-uefi-pxe-on-arm-aarch64-arm64-and-x86-64-amd64.md#netboot-the-server-installer-via-uefi-pxe-on-arm-aarch64-arm64-and-x86-64-amd64) •
  [Choose between the arm64 and arm64+largemem installer options](how-to/installation/advanced-installation/choosing-between-the-arm64-and-arm64-largemem-installer-options.md#choosing-between-the-arm64-and-arm64-largemem-installer-options)
* **ppc64el:**
  [ppc64el netboot install](how-to/installation/advanced-installation/netboot-the-live-server-installer-on-ibm-power-ppc64el-with-petitboot.md#netboot-the-live-server-installer-on-ibm-power-ppc64el-with-petitboot) •
  [Virtual CD-ROM and Petitboot install on ppc64el](how-to/installation/advanced-installation/how-to-start-a-live-server-installation-on-ibm-power-ppc64el-with-a-virtual-cd-rom-and-petitboot.md#how-to-start-a-live-server-installation-on-ibm-power-ppc64el-with-a-virtual-cd-rom-and-petitboot)
* **s390x:**
  [s390x install via z/VM](how-to/installation/advanced-installation/interactive-live-server-installation-on-ibm-z-vm-s390x.md#interactive-live-server-installation-on-ibm-z-vm-s390x) •
  [Non-interactive IBM z/VM autoinstall (s390x)](how-to/installation/advanced-installation/non-interactive-ibm-z-vm-autoinstall-s390x.md#non-interactive-ibm-z-vm-autoinstall-s390x) •
  [s390x install via LPAR](how-to/installation/advanced-installation/interactive-live-server-installation-on-ibm-z-lpar-s390x.md#interactive-live-server-installation-on-ibm-z-lpar-s390x) •
  [Non-interactive IBM Z LPAR autoinstall (s390x)](how-to/installation/advanced-installation/non-interactive-ibm-z-lpar-autoinstall-s390x.md#non-interactive-ibm-z-lpar-autoinstall-s390x)

<!--
This is the syntax with the sphinx-structured-toc extension and MyST. It isn't quite working yet, hence disabling for now.

:::{domain}
::::{slice} Basic installation
{doc}\`installation/create-a-bootable-usb-stick\`
{doc}\`installation/install-ubuntu-desktop\`
{doc}\`installation/install-ubuntu-server\`
{doc}\`installation/attach-your-ubuntu-pro-subscription\`
{doc}\`installation/system-requirements\`
::::
::::{slice} Disk encryption
{doc}\`installation/disk-encryption/hardware-backed-disk-encryption\`
{doc}\`installation/disk-encryption/encrypt-your-disk-with-tpm\`
{doc}\`installation/disk-encryption/configure-hardware-backed-disk-encryption\`
{doc}\`installation/disk-encryption/hardware-backed-disk-encryption-requirements\`
{doc}\`installation/disk-encryption/recover-data-from-hardware-backed-disk-encryption\`
{doc}\`installation/disk-encryption/tpm-backed-luks-decryption-with-clevis\`
::::
::::{slice} Dual-booting
{doc}\`installation/dual-boot/bitlocker-during-ubuntu-installation\`
{doc}\`installation/dual-boot/turn-off-bitlocker-in-windows\`
{doc}\`Intel RST <installation/dual-boot/intel-rst-during-ubuntu-installation>\`
{doc}\`installation/dual-boot/reconfigure-windows-to-use-ahci\`
::::
:::
-->

### Learn the command line

* **Getting started:**
  [Welcome to the terminal](tutorial/learn-the-command-line/welcome-to-the-terminal.md#welcome-to-the-terminal) •
  [Why we use the terminal on Linux](explanation/about-ubuntu/why-we-use-the-terminal-on-linux.md#why-we-use-the-terminal-on-linux) •
  [The Linux command line for beginners](tutorial/learn-the-command-line/the-linux-command-line-for-beginners.md#the-linux-command-line-for-beginners)
* **Going further:**
  [The command line in depth](tutorial/learn-the-command-line/cli-in-depth.md#cli-in-depth) •
  [Terminal multiplexers](reference/command-line/terminal-multiplexers.md#terminal-multiplexers) •
  [Command-line cheat sheet](reference/command-line/cli-cheatsheet.md#cli-cheatsheet)

<!-- TODO:
\* Switching to Ubuntu from other systems: Windows • Macintosh • RedHat • etc
-->
<!--
Essential layers
------------------>

### Graphical interface

* **Introduction:**
  [About Ubuntu Desktop](explanation/about-ubuntu/about-ubuntu-desktop.md#about-ubuntu-desktop)
* **Desktop navigation:**
  [Keyboard navigation shortcuts](reference/graphical-interface/keyboard-navigation-shortcuts.md#keyboard-navigation-shortcuts) •
  [What is the Menu key?](explanation/graphical-interface/what-is-the-menu-key.md#what-is-the-menu-key)
* **Screen sharing and recording:**
  [Record the screen](how-to/graphical-interface/record-the-screen.md#record-the-screen) •
  [Share your desktop remotely](how-to/graphical-interface/share-your-desktop-remotely.md#share-your-desktop-remotely) •
  [Access a remote desktop](how-to/graphical-interface/access-a-remote-desktop.md#access-a-remote-desktop)
* **Configuration:**
  [Start an application at login](how-to/graphical-interface/start-an-application-at-login.md#start-an-application-at-login) •
  [Change the default terminal](how-to/graphical-interface/change-the-default-terminal.md#change-the-default-terminal)
* **Troubleshooting:**
  [Troubleshoot Bluetooth](how-to/graphical-interface/troubleshoot/bluetooth.md#troubleshoot-bluetooth)

### Software management

* **Introduction:**
  [Managing software tutorial](tutorial/learn-the-command-line/managing-software.md#managing-software)
* **Packages:**
  [Snap and deb packages](explanation/software/packages/snap-and-deb-packages.md#snap-and-deb-packages) •
  [Install and manage packages](how-to/software/packages/package-management.md#package-management) •
  [Install an application](how-to/software/packages/install-an-application.md#install-an-application) •
  [Remove an application](how-to/software/packages/remove-an-application.md#remove-an-application) •
  [How to report a bug in Ubuntu Server](how-to/software/packages/report-a-bug.md#report-a-bug)
* **Configuration and sources:**
  [Configuration managers](explanation/software/configuration-and-sources/config-managers.md#config-managers) •
  [Changing package files](explanation/software/configuration-and-sources/changing-package-files.md#changing-package-files) •
  [Add a software repository](how-to/software/configuration-and-sources/add-a-software-repository.md#add-a-software-repository) •
  [Third party repository usage](explanation/software/configuration-and-sources/third-party-repository-usage.md#third-party-repository-usage)
* **Updates:**
  [Automatic updates](how-to/software/updates/automatic-updates.md#automatic-updates) •
  [How to use the Ubuntu snapshot service](how-to/software/updates/snapshot-service.md#snapshot-service) •
  [About apt upgrade and phased updates](explanation/software/updates/about-apt-upgrade-and-phased-updates.md#about-apt-upgrade-and-phased-updates) •
  [Advance testing of updates in best-practice server deployments](explanation/software/updates/advance-testing-of-updates-in-best-practice-server-deployments.md#advance-testing-of-updates-in-best-practice-server-deployments)
* **System releases and support:**
  [Upgrade Ubuntu Desktop](how-to/system-management/releases-and-support/upgrade-ubuntu-desktop.md#upgrade-ubuntu-desktop) •
  [How to upgrade your Ubuntu Server release](how-to/system-management/releases-and-support/upgrade-ubuntu-server.md#upgrade-ubuntu-server) •
  [Switch between an LTS and interim release](how-to/system-management/releases-and-support/switch-between-an-lts-and-interim-release.md#switch-between-an-lts-and-interim-release)
* **System utilities:**
  [sudo-rs](reference/system-utilities/sudo-rs.md#sudo-rs) •
  [pam_motd](reference/system-utilities/pam-motd.md#pam-motd) •
  [Install languages](how-to/system-management/system-utilities/install-languages.md#install-languages)
* **Drivers:**
  [Install NVIDIA drivers](how-to/graphical-interface/gpu-drivers/install-nvidia-drivers.md#install-nvidia-drivers)

### System management

* **Releases and support:**
  [Upgrade Ubuntu Desktop](how-to/system-management/releases-and-support/upgrade-ubuntu-desktop.md#upgrade-ubuntu-desktop) •
  [How to upgrade your Ubuntu Server release](how-to/system-management/releases-and-support/upgrade-ubuntu-server.md#upgrade-ubuntu-server) •
  [Switch between an LTS and interim release](how-to/system-management/releases-and-support/switch-between-an-lts-and-interim-release.md#switch-between-an-lts-and-interim-release)
* **Utilities:**
  [sudo-rs](reference/system-utilities/sudo-rs.md#sudo-rs) •
  [pam_motd](reference/system-utilities/pam-motd.md#pam-motd) •
  [Install languages](how-to/system-management/system-utilities/install-languages.md#install-languages)
* **Hardware:**
  [Ubuntu Desktop hardware stack](explanation/system-management/hardware/hardware-stack.md#hardware-stack)

### Storage

* **Introduction:**
  [About Logical Volume Management (LVM)](explanation/storage/about-lvm.md#about-lvm) •
  [How to manage logical volumes](how-to/storage/manage-logical-volumes.md#manage-logical-volumes) •
  [iSCSI initiator (or client)](how-to/storage/iscsi-initiator-or-client.md#iscsi-initiator-or-client)
* **Multipath:**
  [Introduction to device mapper multipathing (“multipath”)](explanation/storage/multipath/intro-to-multipath.md#intro-to-multipath) •
  [Multipath configuration options and overview](explanation/storage/multipath/configuring-multipath.md#configuring-multipath) •
  [Multipath configuration examples](explanation/storage/multipath/multipath-configuration-examples.md#multipath-configuration-examples) •
  [Common tasks and procedures](explanation/storage/multipath/common-multipath-tasks-and-procedures.md#common-multipath-tasks-and-procedures)
* **Databases:**
  [Databases](how-to/storage/databases/index.md#databases) •
  [Install and configure a MySQL server](how-to/storage/databases/install-mysql.md#install-mysql) •
  [Install and configure PostgreSQL](how-to/storage/databases/install-postgresql.md#install-postgresql)
* **Backups and version control:**
  [Backups and version control](how-to/storage/backups/index.md#backups-and-version-control) •
  [How to install and configure Bacula](how-to/storage/backups/install-bacula.md#install-bacula) •
  [How to install and configure rsnapshot](how-to/storage/backups/install-rsnapshot.md#install-rsnapshot) •
  [How to back up using shell scripts](how-to/storage/backups/back-up-using-shell-scripts.md#back-up-using-shell-scripts) •
  [etckeeper](how-to/storage/backups/install-etckeeper.md#install-etckeeper) •
  [How to set up Gitolite](how-to/storage/backups/install-gitolite.md#install-gitolite)

### Networking

* **Introduction:**
  [Introduction to networking](explanation/networking/intro-to-networking.md#intro-to-networking) •
  [Networking key concepts](explanation/networking/networking-key-concepts.md#networking-key-concepts) •
  [About Netplan](explanation/networking/about-netplan.md#about-netplan) •
  [Configuring networks](explanation/networking/configuring-networks.md#configuring-networks)
* **Network tools:**
  [Domain Name Service (DNS)](how-to/networking/network-tools/install-dns.md#install-dns) •
  [How to use Open vSwitch with DPDK](how-to/networking/network-tools/dpdk-with-open-vswitch.md#dpdk-with-open-vswitch) •
  [Install and maintain DOCA-OFED](how-to/networking/network-tools/install-doca-ofed.md#install-doca-ofed) •
  [Traffic shaping with tc and CAKE](how-to/networking/network-tools/traffic-shaping-tc-cake.md#traffic-shaping-tc-cake) •
  [About DPDK](explanation/networking/about-dpdk.md#about-dpdk)
* **Sharing:**
  [Host files with an FTP server](how-to/networking/sharing/ftp.md#ftp) •
  [Install and configure a CUPS print server](how-to/networking/sharing/cups-print-server.md#cups-print-server) •
  [Network File System (NFS)](how-to/networking/sharing/install-nfs.md#install-nfs)
* **DHCP:**
  [About DHCP](explanation/networking/about-dhcp.md#about-dhcp) •
  [How to install and configure isc-kea](how-to/networking/dhcp/install-isc-kea.md#install-isc-kea) •
  [How to install and configure isc-dhcp-server](how-to/networking/dhcp/install-isc-dhcp-server.md#install-isc-dhcp-server)
* **Time:**
  [About time synchronization](explanation/networking/about-time-synchronization.md#about-time-synchronization) •
  [How to serve the Network Time Protocol with Chrony](how-to/networking/time/serve-ntp-with-chrony.md#serve-ntp-with-chrony) •
  [Synchronize time using chrony](how-to/networking/time/chrony-client.md#chrony-client) •
  [Synchronize time using timedatectl and timesyncd](how-to/networking/time/timedatectl-and-timesyncd.md#timedatectl-and-timesyncd)

### Authentication

* **Smart cards:**
  [Smart card authentication](how-to/authentication/smart-card-authentication.md#smart-card-authentication) •
  [Smart card authentication with SSH](how-to/authentication/smart-card-authentication-with-ssh.md#smart-card-authentication-with-ssh) •
  [Log in using a smart card](how-to/authentication/log-in-using-a-smart-card.md#log-in-using-a-smart-card) •
  [Enable smart cards in snapped browsers](how-to/authentication/enable-smart-cards-in-snapped-browsers.md#enable-smart-cards-in-snapped-browsers)

<!--
Features
---------->

### Services

* **Web services:**
  [Introduction to web services](explanation/servers/web-services/intro-to-web-services.md#intro-to-web-services) •
  [About web servers](explanation/servers/web-services/about-web-servers.md#about-web-servers) •
  [About Squid proxy servers](explanation/servers/web-services/about-squid-proxy-servers.md#about-squid-proxy-servers) •
  [How to install a Squid server](how-to/servers/web-services/install-a-squid-server.md#install-a-squid-server) •
  [How to install Apache2](how-to/servers/web-services/install-apache2.md#install-apache2) •
  [How to configure Apache2 settings](how-to/servers/web-services/configure-apache2-settings.md#configure-apache2-settings) •
  [How to use Apache2 modules](how-to/servers/web-services/use-apache2-modules.md#use-apache2-modules) •
  [How to install nginx](how-to/servers/web-services/install-nginx.md#install-nginx) •
  [How to configure nginx](how-to/servers/web-services/configure-nginx.md#configure-nginx) •
  [How to use nginx modules](how-to/servers/web-services/use-nginx-modules.md#use-nginx-modules) •
  [How to install and configure PHP](how-to/servers/web-services/install-php.md#install-php) •
  [How to install and configure Ruby on Rails](how-to/servers/web-services/install-ruby-on-rails.md#install-ruby-on-rails)
* **Mail services:**
  [Mail services](how-to/servers/mail-services/index.md#mail-services) •
  [Install and configure Postfix](how-to/servers/mail-services/install-postfix.md#install-postfix) •
  [Install and configure Exim4](how-to/servers/mail-services/install-exim4.md#install-exim4) •
  [Install and configure Dovecot](how-to/servers/mail-services/install-dovecot.md#install-dovecot)

### Virtualization and containers in Ubuntu

* **Introduction:**
  [Introduction to virtualization](explanation/virtualization/intro-to-virtualization.md#intro-to-virtualization)
* **Virtual machines:**
  [VM tools in the Ubuntu space](explanation/virtualization/virtual-machines/vm-tools-in-the-ubuntu-space.md#vm-tools-in-the-ubuntu-space) •
  [How to create a VM with Multipass](how-to/virtualization/virtual-machines/multipass.md#multipass) •
  [Create cloud image VMs with UVtool](how-to/virtualization/virtual-machines/cloud-image-vms-with-uvtool.md#cloud-image-vms-with-uvtool) •
  [LXD containers and virtual machines](how-to/virtualization/virtual-machines/lxd.md#lxd) •
  [QEMU](how-to/virtualization/virtual-machines/qemu.md#qemu) •
  [QEMU Machine types](explanation/virtualization/virtual-machines/qemu-machine-types.md#qemu-machine-types) •
  [Live migration with libvirt/QEMU](explanation/virtualization/virtual-machines/live-migration.md#live-migration) •
  [QEMU microvm](explanation/virtualization/virtual-machines/qemu-microvm.md#qemu-microvm) •
  [How to enable nested virtualization](how-to/virtualization/virtual-machines/enable-nested-virtualization.md#enable-nested-virtualization)
* **Containers:**
  [Container tools in the Ubuntu space](explanation/virtualization/containers/container-tools-in-the-ubuntu-space.md#container-tools-in-the-ubuntu-space) •
  [LXD containers and virtual machines](how-to/virtualization/virtual-machines/lxd.md#lxd) •
  [Docker for system admins](how-to/virtualization/containers/docker-for-system-admins.md#docker-for-system-admins) •
  [Docker storage, networking, and logging](explanation/virtualization/containers/docker-storage-networking-and-logging.md#docker-storage-networking-and-logging) •
  [About rock images](explanation/virtualization/containers/about-rock-images.md#about-rock-images) •
  [How to run rocks on your server](how-to/virtualization/containers/run-rocks-on-your-server.md#run-rocks-on-your-server)
* **VM tooling:**
  [Confidential Computing with AMD](how-to/virtualization/vm-tooling/sev-snp.md#sev-snp) •
  [Confidential Computing with Intel Trust Domain Extensions (TDX)](how-to/virtualization/vm-tooling/intel-tdx.md#intel-tdx) •
  [Virtualization Hardware Enablement Stack](how-to/virtualization/vm-tooling/virt-hwe.md#virt-hwe) •
  [Libvirt](how-to/virtualization/vm-tooling/libvirt.md#libvirt) •
  [Virtual Machine Manager](how-to/virtualization/vm-tooling/virtual-machine-manager.md#virtual-machine-manager) •
  [GPU virtualisation with QEMU/KVM](how-to/virtualization/gpu-virtualization-with-qemu-kvm.md#gpu-virtualization-with-qemu-kvm)

<!--
Resources and interfaces
-------------------------->

### Windows integration

* **Active Directory:**
  [Introduction to Active Directory integration](explanation/windows-integration/active-directory/intro-to-ad-integration.md#intro-to-ad-integration) •
  [Join a domain with winbind: preparation](how-to/windows-integration/active-directory/join-a-domain-with-winbind-preparation.md#join-a-domain-with-winbind-preparation) •
  [Choosing an integration method](explanation/windows-integration/active-directory/choosing-an-integration-method.md#choosing-an-integration-method) •
  [Join a simple domain with the rid backend](how-to/windows-integration/active-directory/join-a-simple-domain-with-the-rid-backend.md#join-a-simple-domain-with-the-rid-backend) •
  [Join a forest with the rid backend](how-to/windows-integration/active-directory/join-a-forest-with-the-rid-backend.md#join-a-forest-with-the-rid-backend) •
  [Join a forest with the autorid backend](how-to/windows-integration/active-directory/join-a-forest-with-the-autorid-backend.md#join-a-forest-with-the-autorid-backend) •
  [Security identifiers (SIDs)](explanation/windows-integration/active-directory/security-identifiers-sids.md#security-identifiers-sids) •
  [Identity Mapping (idmap) backends](explanation/windows-integration/active-directory/identity-mapping-idmap-backends.md#identity-mapping-idmap-backends) •
  [The RID IDMap backend](explanation/windows-integration/active-directory/the-rid-idmap-backend.md#the-rid-idmap-backend) •
  [The AutoRID IDMap backend](explanation/windows-integration/active-directory/the-autorid-idmap-backend.md#the-autorid-idmap-backend)
* **Samba:**
  [Introduction to Samba](explanation/windows-integration/samba/intro-to-samba.md#intro-to-samba) •
  [Provisioning a Samba Active Directory Domain Controller](how-to/windows-integration/samba/provision-samba-ad-controller.md#provision-samba-ad-controller) •
  [Member server in an Active Directory domain](how-to/windows-integration/samba/member-server-in-an-ad-domain.md#member-server-in-an-ad-domain) •
  [Set up Samba as a file server](how-to/windows-integration/samba/file-server.md#samba-file-server) •
  [Set up Samba as a print server](how-to/windows-integration/samba/print-server.md#samba-print-server) •
  [Share access controls](how-to/windows-integration/samba/share-access-controls.md#share-access-controls) •
  [Create a Samba AppArmor profile](how-to/windows-integration/samba/apparmor-profile.md#samba-apparmor-profile) •
  [How to mount CIFS shares permanently](how-to/windows-integration/samba/mount-cifs-shares-permanently.md#mount-cifs-shares-permanently) •
  [NT4 domain controller (legacy)](how-to/windows-integration/samba/nt4-domain-controller-legacy.md#nt4-domain-controller-legacy) •
  [OpenLDAP backend (legacy)](how-to/windows-integration/samba/openldap-backend-legacy.md#openldap-backend-legacy)
* **Virtualization on Windows:**
  [How to set up Ubuntu on Hyper-V](how-to/windows-integration/ubuntu-on-hyper-v.md#ubuntu-on-hyper-v)

<!--
Quality
--------->

### Accessibility

#### Visual impairments

* **Blindness:**
  [Get started with the screen reader](tutorial/get-started-with-the-screen-reader.md#get-started-with-the-screen-reader) •
  [Read the screen aloud](how-to/accessibility/visual-impairments/read-screen-aloud.md#read-screen-aloud) •
  [Read the screen in Braille](how-to/accessibility/visual-impairments/read-screen-in-braille.md#read-screen-in-braille) •
  [Navigate the screen using the screen reader](how-to/accessibility/visual-impairments/navigate-the-screen-using-the-screen-reader.md#navigate-the-screen-using-the-screen-reader) •
  [Read documents and web pages using the screen reader](how-to/accessibility/visual-impairments/read-documents-and-web-pages-using-the-screen-reader.md#read-documents-and-web-pages-using-the-screen-reader) •
  [Add, edit, or remove dictionary entries](how-to/accessibility/visual-impairments/add-dictionary-entries.md#add-dictionary-entries) •
  [Screen reader preferences](reference/graphical-interface/orca-preferences/index.md#orca-preferences) •
  [Orca Structural Navigation commands](reference/graphical-interface/orca-structural-navigation-commands.md#orca-structural-navigation-commands)  •
  [Improve screen reader usability](how-to/accessibility/visual-impairments/improve-screen-reader-usability.md#improve-screen-reader-usability)
* **Low vision:**
  [Adjust the contrast](how-to/accessibility/visual-impairments/adjust-the-contrast.md#adjust-the-contrast) •
  [Change text size on the screen](how-to/accessibility/visual-impairments/change-text-size-on-the-screen.md#change-text-size-on-the-screen) •
  [Magnify a screen area](how-to/accessibility/visual-impairments/magnify-a-screen-area.md#magnify-a-screen-area) •
  [Make the keyboard cursor blink](how-to/accessibility/visual-impairments/make-the-keyboard-cursor-blink.md#make-the-keyboard-cursor-blink)

#### Hearing impairments

* **Alerts:**
  [Flash the screen for alert sounds](how-to/accessibility/hearing-impairments/flash-the-screen-for-alert-sounds.md#flash-the-screen-for-alert-sounds)

#### Mobility impairments

* **Mouse movement:**
  [Adjust the speed of the mouse and touchpad](how-to/accessibility/mobility-impairments/adjust-the-speed-of-the-mouse-and-touchpad.md#adjust-the-speed-of-the-mouse-and-touchpad) •
  [Click and move the mouse pointer using the keypad](how-to/accessibility/mobility-impairments/click-and-move-the-mouse-pointer-using-the-keypad.md#click-and-move-the-mouse-pointer-using-the-keypad)
* **Clicking and dragging:**
  [Adjust the double-click speed](how-to/accessibility/mobility-impairments/adjust-the-double-click-speed.md#adjust-the-double-click-speed) •
  [Simulate a right mouse click](how-to/accessibility/mobility-impairments/simulate-a-right-mouse-click.md#simulate-a-right-mouse-click) •
  [Simulate clicking by hovering](how-to/accessibility/mobility-impairments/simulate-clicking-by-hovering.md#simulate-clicking-by-hovering)
* **Keyboard use:**
  [Navigate the interface using the keyboard](how-to/accessibility/mobility-impairments/navigate-the-interface-using-the-keyboard.md#navigate-the-interface-using-the-keyboard) •
  [Manage repeated key presses](how-to/accessibility/mobility-impairments/manage-repeated-key-presses.md#manage-repeated-key-presses) •
  [Turn on bounce keys](how-to/accessibility/mobility-impairments/turn-on-bounce-keys.md#turn-on-bounce-keys) •
  [Turn on slow keys](how-to/accessibility/mobility-impairments/turn-on-slow-keys.md#turn-on-slow-keys) •
  [Turn on sticky keys](how-to/accessibility/mobility-impairments/turn-on-sticky-keys.md#turn-on-sticky-keys) •
  [Use an on-screen keyboard](how-to/accessibility/mobility-impairments/use-an-on-screen-keyboard.md#use-an-on-screen-keyboard)
* **Development reference:**
  [Accessibility stack](explanation/graphical-interface/accessibility-stack.md#accessibility-stack) •
  [AT-SPI DBus XML interfaces](reference/graphical-interface/at-spi-dbus-xml-interfaces/index.md#at-spi-dbus-xml-interfaces)

### Security

* **Introduction:**
  [Introduction to security](explanation/security/intro-to-security.md#intro-to-security) •
  [Security suggestions](explanation/security/security-suggestions.md#security-suggestions) •
  [AppArmor](how-to/security/apparmor.md#apparmor) •
  [Firewall](how-to/security/firewalls.md#firewalls) •
  [User management](how-to/security/user-management.md#user-management) •
  [Console security](how-to/security/console-security.md#console-security)
* **SSH:**
  [OpenSSH server](how-to/security/ssh/openssh-server.md#openssh-server) •
  [OpenSSH crypto configuration](explanation/security/ssh/openssh-crypto-configuration.md#openssh-crypto-configuration) •
  [Two factor authentication with TOTP/HOTP](how-to/security/ssh/two-factor-authentication-with-totp-or-hotp.md#two-factor-authentication-with-totp-or-hotp) •
  [Two factor authentication with U2F/FIDO](how-to/security/ssh/two-factor-authentication-with-u2f-or-fido.md#two-factor-authentication-with-u2f-or-fido)
* **VPNs:**
  [OpenVPN client implementations](explanation/security/vpns/openvpn-client-implementations.md#openvpn-client-implementations) •
  [How to install and use OpenVPN](how-to/security/vpns/install-openvpn.md#install-openvpn)
* **WireGuard VPN:**
  [Introduction to WireGuard VPN](explanation/security/vpns/wireguard-vpn/intro-to-wireguard-vpn.md#intro-to-wireguard-vpn) •
  [WireGuard VPN peer-to-site](how-to/security/vpns/wireguard-vpn/peer-to-site.md#wireguard-vpn-peer-to-site) •
  [WireGuard VPN peer-to-site (on router)](how-to/security/vpns/wireguard-vpn/peer-to-site-on-router.md#wireguard-vpn-peer-to-site-on-router) •
  [WireGuard on an internal system (peer-to-site)](how-to/security/vpns/wireguard-vpn/on-an-internal-system.md#wireguard-on-an-internal-system) •
  [WireGuard VPN site-to-site](how-to/security/vpns/wireguard-vpn/site-to-site.md#wireguard-vpn-site-to-site) •
  [Using the VPN as the default gateway](how-to/security/vpns/wireguard-vpn/vpn-as-the-default-gateway.md#vpn-as-the-default-gateway) •
  [Common tasks in WireGuard VPN](how-to/security/vpns/wireguard-vpn/common-tasks.md#common-tasks-in-wireguard-vpn) •
  [Security tips for WireGuard VPN](how-to/security/vpns/wireguard-vpn/security-tips.md#security-tips-for-wireguard-vpn) •
  [Troubleshooting WireGuard VPN](how-to/security/vpns/wireguard-vpn/troubleshooting.md#troubleshooting-wireguard-vpn)
* **Cryptography:**
  [Introduction to cryptographic libraries](explanation/security/cryptography/intro-to-crypto-libraries.md#intro-to-crypto-libraries) •
  [OpenSSL](explanation/security/cryptography/openssl.md#openssl) •
  [GnuTLS](explanation/security/cryptography/gnutls.md#gnutls) •
  [Network Security Services (NSS)](explanation/security/cryptography/network-security-services-nss.md#network-security-services-nss) •
  [Java cryptography configuration](explanation/security/cryptography/java-cryptography-configuration.md#java-cryptography-configuration) •
  [Troubleshooting TLS/SSL](explanation/security/cryptography/troubleshooting-tls-ssl.md#troubleshooting-tls-ssl)
* **DNSSEC:**
  [DNSSEC](how-to/security/dnssec/index.md#dnssec) •
  [Installing DNS Security Extensions (DNSSEC)](how-to/security/dnssec/install-dnssec.md#install-dnssec) •
  [BIND 9 DNSSEC cryptography selection](explanation/security/dnssec/bind-9-dnssec-cryptography-selection.md#bind-9-dnssec-cryptography-selection) •
  [Basic DNSSEC troubleshooting](how-to/security/dnssec/dnssec-troubleshooting.md#dnssec-troubleshooting)
* **Certificates:**
  [Certificates](how-to/security/certificates/index.md#certificates) •
  [Obtain TLS certificates](how-to/security/certificates/obtain-tls-certificates.md#obtain-tls-certificates) •
  [Install a root CA certificate in the trust store](how-to/security/certificates/install-a-root-ca-certificate-in-the-trust-store.md#install-a-root-ca-certificate-in-the-trust-store)
* **Ubuntu’s security architecture:**
  [System architecture from a security perspective](reference/security-architecture/index.md#security-architecture) •
  [Layered defense-in-depth architecture](reference/security-architecture/defense-in-depth-layers.md#defense-in-depth-layers) •
  [Kernel, hardware, boot, and storage boundary](reference/security-architecture/kernel-hardware-boundary.md#kernel-hardware-boundary) •
  [Network, userspace, and kernel boundaries](reference/security-architecture/network-userspace-kernel-boundaries.md#network-userspace-kernel-boundaries) •
  [System context and external trust boundaries](reference/security-architecture/system-context.md#system-context) •

### Performance

* **Optimization:**
  [Profile-guided optimization](explanation/performance/optimization/profile-guided-optimization.md#profile-guided-optimization) •
  [Hardware Locality (hwloc)](explanation/performance/optimization/hardware-locality-hwloc.md#hardware-locality-hwloc) •
  [CPU Power states](explanation/performance/optimization/cpu-power-states.md#cpu-power-states) •
  [The cpupower tool](explanation/performance/optimization/the-cpupower-tool.md#the-cpupower-tool) •
  [TuneD profiles](explanation/performance/optimization/tuned-profiles.md#tuned-profiles)
* **Observability:**
  [Set up your LMA stack](how-to/performance/observability/set-up-your-lma-stack.md#set-up-your-lma-stack) •
  [How to install and configure Logwatch](how-to/performance/observability/install-logwatch.md#install-logwatch) •
  [How to install and configure Munin](how-to/performance/observability/install-munin.md#install-munin) •
  [How to install and configure Nagios Core 4](how-to/performance/observability/install-nagios.md#install-nagios) •
  [How to use Nagios with Munin](how-to/performance/observability/use-nagios-with-munin.md#use-nagios-with-munin)
* **Debugging:**
  [About debuginfod](how-to/performance/debugging/about-debuginfod.md#about-debuginfod) •
  [Debug symbol packages](how-to/performance/debugging/debug-symbol-packages.md#debug-symbol-packages) •
  [Kernel crash dump](how-to/performance/debugging/kernel-crash-dump.md#kernel-crash-dump) •
  [Introduction to eBPF](how-to/performance/debugging/ebpf.md#ebpf)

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
  [Introduction to OpenLDAP](explanation/identity-management/intro-to-openldap.md#intro-to-openldap) •
  [Install and configure LDAP](how-to/identity-management/openldap/install-openldap.md#install-openldap) •
  [Set up LDAP access control](how-to/identity-management/openldap/access-control.md#ldap-access-control) •
  [OpenLDAP replication](how-to/identity-management/openldap/replication.md#ldap-replication) •
  [How to set up LDAP users and groups](how-to/identity-management/openldap/users-and-groups.md#ldap-users-and-groups) •
  [LDAP and Transport Layer Security (TLS)](how-to/identity-management/openldap/ldap-and-tls.md#ldap-and-tls) •
  [Backup and restore OpenLDAP](how-to/identity-management/openldap/backup-and-restore.md#ldap-backup-and-restore) •
  [How to configure OpenLDAP with passthrough authentication](how-to/identity-management/openldap/ldap-saslauthd-authentication-intro.md#ldap-saslauthd-authentication-intro) •
  [How to configure OpenLDAP with passthrough SASL authentication using Kerberos](how-to/identity-management/openldap/ldap-saslauthd-kerberos.md#ldap-saslauthd-kerberos) •
  [Set up an LDAP client](how-to/identity-management/openldap/ldap-client.md#ldap-client)
* **Kerberos:**
  [Introduction to Kerberos](explanation/identity-management/intro-to-kerberos.md#intro-to-kerberos) •
  [How to install a Kerberos server](how-to/identity-management/kerberos/install-a-kerberos-server.md#install-a-kerberos-server) •
  [How to configure Kerberos service principals](how-to/identity-management/kerberos/configure-service-principals.md#configure-service-principals) •
  [Kerberos encryption types](how-to/identity-management/kerberos/kerberos-encryption-types.md#kerberos-encryption-types) •
  [How to set up secondary KDC](how-to/identity-management/kerberos/set-up-secondary-kdc.md#set-up-secondary-kdc) •
  [How to set up basic workstation authentication](how-to/identity-management/kerberos/basic-workstation-authentication.md#basic-workstation-authentication) •
  [How to set up Kerberos with OpenLDAP backend](how-to/identity-management/kerberos/kerberos-with-openldap-backend.md#kerberos-with-openldap-backend)
* **Network user authentication:**
  [Introduction to network user authentication with SSSD](explanation/identity-management/intro-to-sssd.md#intro-to-sssd) •
  [How to set up SSSD with Active Directory](how-to/identity-management/sssd/with-active-directory.md#sssd-with-active-directory) •
  [How to set up SSSD with LDAP](how-to/identity-management/sssd/with-ldap.md#sssd-with-ldap) •
  [How to set up SSSD with LDAP and Kerberos](how-to/identity-management/sssd/with-ldap-and-kerberos.md#sssd-with-ldap-and-kerberos) •
  [Troubleshooting SSSD](how-to/identity-management/sssd/troubleshooting.md#troubleshooting-sssd)

#### Clouds

* **Cloud images:**
  [Cloud images](explanation/clouds/find-cloud-images.md#find-cloud-images) •
  [Introduction to cloud-init](explanation/clouds/cloud-init.md#cloud-init)
* **OpenStack:**
  [About OpenStack](explanation/clouds/about-openstack.md#about-openstack)

#### Clusters

* **High Availability:**
  [Introduction to High Availability](explanation/high-availability/intro-to-high-availability.md#intro-to-high-availability) •
  [Pacemaker resource agents](reference/high-availability/pacemaker-resource-agents.md#pacemaker-resource-agents) •
  [Pacemaker fence agents](reference/high-availability/pacemaker-fence-agents.md#pacemaker-fence-agents) •
  [Migrate from crmsh to pcs](https://ubuntu.com/server/docs/reference/high-availability/migrate-from-crmsh-to-pcs/#migrate-from-crmsh-to-pcs) •
  [Distributed Replicated Block Device (DRBD)](how-to/high-availability/install-drbd.md#install-drbd)

## How this documentation is organized

This documentation is divided into several subject areas, each covering a distinct aspect of Ubuntu. Within each area, content follows the [Diátaxis documentation structure](https://diataxis.fr/).

* **Tutorials** take you step-by-step through installing Ubuntu and exploring the user interface.
* **How-to guides** assume you have basic familiarity with Ubuntu. They cover various common tasks and specialized use cases.
* **References** provide cheat sheets, specifications and details on the Ubuntu architecture.
* **Explanations** include topic overviews, background and context and detailed discussion.

<a id="project-and-community"></a>

## Project and community

The Ubuntu operating system is available in several versions, including [Ubuntu Desktop](https://ubuntu.com/desktop), [Ubuntu Server](https://ubuntu.com/server), [Ubuntu on WSL](https://ubuntu.com/wsl) and [Ubuntu Core](https://ubuntu.com/core). Each is tailored to a different audience. If you aren’t sure which one to install, you’re probably looking for Ubuntu Desktop.

As an open source project, Ubuntu warmly welcomes community projects, contributions, suggestions, fixes and constructive feedback.

### Get involved

* Get [community support](https://ubuntu.com/support/community-support)
* Join our [Discourse forum](https://discourse.ubuntu.com/) with spaces for [Ubuntu Desktop](https://discourse.ubuntu.com/c/project/desktop/) and [Ubuntu Server](https://discourse.ubuntu.com/c/project/server/17).
* Join our [online chat on Matrix](https://matrix.to/#/#community:ubuntu.com) with rooms for [Ubuntu Desktop](https://matrix.to/#/#desktop-dev:ubuntu.com) and [Ubuntu Server](https://matrix.to/#/#server:ubuntu.com).
* [Contribute to this documentation](https://github.com/ubuntu/ubuntu-os-documentation/blob/main/CONTRIBUTING.md)

### Releases

* [Release notes for Ubuntu 26.10](https://documentation.ubuntu.com/release-notes/26.10/#ubuntu-26-10-release-notes)
* [Release notes for Ubuntu 26.04 LTS](https://documentation.ubuntu.com/release-notes/26.04/#ubuntu-26-04-lts-release-notes)
* [Release notes for Ubuntu 24.04 LTS](https://documentation.ubuntu.com/release-notes/24.04/#ubuntu-24-04-lts-release-notes)

### Governance and policies

* [Code of conduct](https://ubuntu.com/community/code-of-conduct)

### Commercial support

Get a subscription for security fixes and compliance profiles with [Ubuntu Pro](https://ubuntu.com/pro).
