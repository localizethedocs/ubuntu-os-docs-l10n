Topics: [Explanation](../../../_tags/explanation.md) [System management](../../../_tags/system-management.md)

<a id="about-grub2"></a>

# About GRUB2

Modern Ubuntu systems typically use [UEFI firmware](../../../glossary.md#term-UEFI) in combination with [GUID Partition Table (GPT)](../../../glossary.md#term-GPT) disk layout. In this setup, the UEFI firmware reads the [EFI System Partition (ESP)](../../../glossary.md#term-ESP), which contains the [bootloader](../../../glossary.md#term-bootloader). In Ubuntu, the default bootloader and manager is [GRUB2](../../../glossary.md#term-GRUB).

GRUB2 is a complete rewrite of the original GRUB, with increased flexibility, better scripting support, and enhanced platform compatibility. It supports both legacy BIOS/MBR systems, and modern UEFI/GPT systems, and is capable of booting multiple operating systems. GRUB2 loads its modular components as needed, based on the configuration and environment. Menu display behavior is generally determined by settings in `/etc/default/grub`.

## GRUB2 features

* Scripting support (including conditional logic and functions)
* Dynamic module loading
* Rescue mode
* Support for custom menus, themes, and graphical boot interfaces
* Booting ISO images directly from disk
* Non-x86 platform support (e.g., ARM64)
* Full support for [UUIDs](../../../glossary.md#term-UUIDs)

## During boot

GRUB2 loads before any operating system. As the system starts, GRUB2 either presents a boot menu (and waits for user input) or automatically boots into a default operating system kernel. It is responsible for locating and loading the compressed Ubuntu Linux kernel (`vmlinuz`) and the Initial RAM Filesystem (`initramfs`). These files (and others) are stored in the `/boot` directory.

In older, [BIOS](../../../glossary.md#term-BIOS)-based systems, the **[Master Boot Record (MBR)](../../../glossary.md#term-MBR)** is used to store the initial bootloader code. If nothing is written to the MBR, the BIOS cannot locate a bootable system. Both legacy operating systems, and GRUB in BIOS mode, write initial boot code to the MBR to enable booting from the disk.

## GRUB2 and LVM root setups

Ubuntu systems can be installed using Logical Volume Manager (LVM) to manage the root (`/`) filesystem.

In these cases, GRUB2 needs to be able to read from logical volumes so it can locate the kernel and initrd. GRUB handles this by loading the `lvm.mod` module at boot time, which allows it to read LVM metadata and access both `/boot` and `/` (if they reside on logical volumes).

When using full LVM setups, it is generally recommended to keep `/boot` on a non-LVM partition, but GRUB2 is capable of booting even from LVM-based root filesystems as long as the necessary modules are included in the configuration.

GRUB2 configuration structure:

* **`/etc/default/grub`**: Default menu and boot parameters
* **`/etc/grub.d/`**: Scripts used to build the final GRUB menu
* **`/boot/grub/grub.cfg`**: Generated menu configuration used at boot

#### IMPORTANT
Do not edit the `/boot/grub/grub.cfg` file directly; it gets regenerated.

Changes should be made in `/etc/default/grub` or in `/etc/grub.d/`. After making changes, run:

`user@host:~$ ``sudo update-grub`

This command reads the configuration from both `/etc/default/grub` and the scripts in `/etc/grub.d/`, then generates the updated `/boot/grub/grub.cfg` file.

## Next steps

See [GRUB2 configuration](../../../how-to/system-management/boot-process/grub-configuration.md#grub-configuration) for instructions on how to configure GRUB2.
