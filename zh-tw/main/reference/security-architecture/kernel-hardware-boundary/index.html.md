<a id="kernel-hardware-boundary"></a>

# Kernel, hardware, boot, and storage boundary

This page looks at the lower (see [Layered defense-in-depth architecture](https://ubuntu.com/server/docs/reference/security-architecture/defense-in-depth-layers/#layered-defense-in-depth-architecture)) boundary: how Ubuntu establishes trust in the
code that runs at boot, how it protects data at rest, and how the running
kernel deals with hardware and firmware.

The diagrams on this page follow the
[diagram conventions](index.md#security-architecture-legend). To go to the
explanation of a box, select the box in the diagram.

<a id="security-architecture-boot"></a>

## Verified and measured boot

The boot chain decides which kernel runs. With secure boot enabled each stage
either verifies or measures the next one.

When UEFI Secure Boot is enabled, each boot stage verifies the signature of
the next one before running it:

1. The UEFI firmware verifies `shim`, which is signed by the Microsoft UEFI
   certificate authority (CA).
2. `shim` verifies GRUB, which is signed by Canonical. `shim` also accepts
   code signed with a Machine Owner Key (MOK) that you enrolled.
3. GRUB asks `shim` to verify the Linux kernel, which is signed by Canonical.
4. The kernel enables lockdown in integrity mode, and only loads kernel
   modules with a valid signature.

GRUB also loads the initial RAM file system (`initramfs`). Ubuntu generates
the `initramfs` on the system when you install or update a kernel, so it is not
signed, and Secure Boot does not verify it.

Without UEFI Secure Boot the chain of trust is not complete, and therefore
kernel lockdown and module signature enforcement are not enabled by default.
They work independently though and can still be enabled.

If the system has a Trusted Platform Module (TPM) 2.0, the firmware and the
boot chain extend a measurement of each stage, its configuration, and the
`initramfs` into the TPM’s Platform Configuration Registers (PCRs). The PCR
values do not stop a modified system from booting, but the TPM only releases
secrets sealed to the expected PCR values. See
[UEFI Secure Boot](https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/)
and
[Trusted Platform Module](https://documentation.ubuntu.com/security/security-features/platform-protections/trusted-platform-module/).

<a id="security-architecture-data-at-rest"></a>

## Data at rest and key protection

Encryption protects data on disk, and the kernel protects the keys in memory.

<a id="security-architecture-full-disk-encryption"></a>

### Full disk encryption

Both the Ubuntu Server and the Ubuntu Desktop installers can encrypt the disk
with Linux Unified Key Setup (LUKS) and `dm-crypt`, for example by encrypting
the Logical Volume Manager (LVM) volume group. By default, you unlock the disk
at boot with a passphrase. See
[full disk encryption](https://documentation.ubuntu.com/security/security-features/storage/encryption-full-disk/)
and [encrypted LVM](https://documentation.ubuntu.com/security/security-features/storage/encrypted-lvm/).

<a id="security-architecture-tpm-unlock"></a>

### TPM-backed unlocking

On supported hardware, which provides UEFI Secure Boot, a TPM 2.0, and an
IOMMU, the Ubuntu Desktop installer offers TPM-backed full disk encryption.
The kernel and `initramfs` are then delivered as a single signed image, so
that Secure Boot verifies both, and the TPM releases the disk key only if the
measured boot state matches the expected state. On Ubuntu Server, and on any
existing LUKS installation, you can bind the encrypted volume to the TPM with
Clevis to unlock it without a passphrase, which suits unattended systems. See
[TPM-based LUKS decryption with Clevis](../../how-to/installation/disk-encryption/tpm-backed-luks-decryption-with-clevis.md#tpm-backed-luks-decryption-with-clevis).

#### NOTE
In Ubuntu 24.04 LTS, TPM-backed FDE in the Desktop installer is an
experimental feature.

<a id="security-architecture-keyrings"></a>

### Kernel keyrings

Kernel keyrings hold keys, such as disk encryption keys and authentication
tokens, in kernel memory with per-key access control. Processes access them
with . See .

<a id="security-architecture-hardware-boundary"></a>

## Runtime hardware and firmware boundary

At runtime, the kernel controls which code it loads, which devices it accepts,
and which memory devices can reach.

Other pages describe further elements of this diagram. See [Linux Vendor Firmware Service (LVFS)](system-context.md#security-architecture-lvfs).

<a id="module-signature-check"></a>

### Module signature check

* Stock modules

  Modules represent code running with kernel privileges, but are artifacts on disk that
  could be tampered with. Therefore there are multiple [Kernel protections](https://documentation.ubuntu.com/security/security-features/kernel-protections/#kernel-protections)
  that help to control module loading.
  With Secure Boot enabled, the kernel only loads modules signed by Canonical.
* Third party kernel modules

  The kernel can also load modules signed with an enrolled MOK. When you install
  a third-party driver with DKMS, Ubuntu signs the module with a MOK, which you
  enroll at the next boot.

<a id="security-architecture-devices"></a>

### Kernel drivers and udev

The kernel drivers and  handle every new device. Data on
removable media is untrusted input. To control which USB devices the system
accepts, you can install . See
[devices](https://documentation.ubuntu.com/security/security-features/platform-protections/devices/).

<a id="security-architecture-dma"></a>

### IOMMU

An Input-Output Memory Management Unit (IOMMU) restricts which memory a device
can access through DMA. This protects against malicious peripherals, such as
Thunderbolt devices. The protection depends on hardware support and firmware
settings.

<a id="security-architecture-firmware-updates"></a>

### Firmware updates (fwupd)

`fwupd` downloads firmware from the LVFS, verifies the signed metadata, and
installs the update through the device’s or system’s update mechanism.
