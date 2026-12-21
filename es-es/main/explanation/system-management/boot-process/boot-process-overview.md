Topics: [Explanation](../../../_tags/explanation.md) [System management](../../../_tags/system-management.md)

<a id="boot-process-overview"></a>

# Boot process overview

This page outlines the boot flow used in Ubuntu: from the moment the device is powered on, to the point where it ready for you to use.

## Hardware initialization

**Components involved:** UEFI

The system’s firmware wakes up and performs a [Power-On Self-Test (POST)](../../../glossary.md#term-POST). This is to verify that important hardware (like memory, CPU, and connected devices like keyboards) are functioning.

The firmware checks its boot order sequence, finds the bootable drive, and once found, locates the EFI System Partition (ESP) and runs the [bootloader](../../../glossary.md#term-bootloader).

For legacy BIOS systems that don’t have an ESP, the boot code is read from the [MBR](../../../glossary.md#term-MBR). For more information, see [About GRUB2](about-grub2.md#about-grub2).

## The bootloader

**Components involved:** GRUB2

The Grand Unified Bootloader (GRUB2) takes over. If you are dual-booting your machine, this is the step where you are asked which OS you want to use (e.g. Ubuntu or Windows).

GRUB2 locates the compressed Ubuntu Linux kernel (`vmlinuz`) and the Initial RAM Filesystem, `initramfs` (sometimes called `initrd.img` for backwards compatibility) on your disk. It loads both of these and hands off execution control to the kernel.

see [About GRUB2](about-grub2.md#about-grub2) for more details about GRUB2.

## The kernel

**Components involved:** `vmlinuz` and `initramfs`

In Ubuntu, the Linux kernel manages system resources, and is the layer of software between the hardware itself, and the applications run by users. The kernel assigns each application a [process ID (PID)](../../../how-to/system-management/process-management.md#process-management) and actively manages the resources allocated for each process.

During the boot process, after the bootloader is done, the kernel decompresses itself, initializes the CPU cores, and sets up system memory. Since the kernel can’t yet read complex storage setups (like encrypted drives or RAID arrays), it mounts `initramfs` as a temporary/ephemeral root filesystem.

Using `initramfs` as a temporary filesystem provides the kernel with the essential components it needs to unlock and mount the real, physical root partition (`/`). After the real root filesystem is mounted, the kernel drops `initramfs` and switches over to the real disk.

<a id="boot-process-init-system"></a>

## The init system

**Components involved:** `systemd`

The first [userspace](../../../glossary.md#term-userspace) program run by the kernel is `/sbin/init` – the init system – which, in Ubuntu, is a symlink to `systemd`.

`systemd` is the system service manager that loads all the necessary foundational processes and tools needed to prepare the user environment. It mounts additional drives that may be listed in `/etc/fstab`, and brings up all system services in parallel (logging, networking, Bluetooth).

At this stage, there is a divergence depending on whether you are loading Ubuntu Desktop or Ubuntu Server.

* For Ubuntu Server, `systemd` targets its default goal to `multi-user.target`, and provides a terminal view to the user.
* For Ubuntu Desktop, `systemd` targets `graphical.target` instead, and after fulfilling the requirements of `multi-user.target`, continues to setting up the graphical user display as outlined below.

See [Systemd overview](../system-services/systemd-overview.md#systemd-overview) for more details on `systemd` services.

## Display Manager

**Components involved:** `gdm3`

After `systemd` has brought up the foundational services and they are running, it launches the GNOME Display Manager (GDM3).
GDM3 starts the display server (Wayland or [X.Org](http://X.Org)) to handle graphics, and renders the graphical login screen that the user interacts with.

## User Session

**Components involved:** display manager (e.g. GNOME Desktop, KDE, Sway)

At this point, the user is asked to authenticate. After the password has been accepted, the GDM3 hands off control to the user session. It launches the desktop environment, applies the user’s personal settings, and starts the [systemd](../system-services/systemd-overview.md#systemd-overview) user session, which can then start systemd user units such as services and timers, etc.

## Process summary
