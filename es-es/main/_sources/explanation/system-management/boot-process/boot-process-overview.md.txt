---
myst:
  html_meta:
    description: Explanation of the Ubuntu boot process, from firmware initialization through GRUB2, the kernel, systemd, and the graphical login.
---

```{tags}
Explanation,
System management
```

(boot-process-overview)=
# Boot process overview

This page outlines the boot flow used in Ubuntu: from the moment the device is powered on, to the point where it ready for you to use.


## Hardware initialization

**Components involved:** UEFI

The system's firmware wakes up and performs a {term}`Power-On Self-Test (POST) <POST>`. This is to verify that important hardware (like memory, CPU, and connected devices like keyboards) are functioning.

The firmware checks its boot order sequence, finds the bootable drive, and once found, locates the EFI System Partition (ESP) and runs the {term}`bootloader`.

For legacy BIOS systems that don't have an ESP, the boot code is read from the {term}`MBR`. For more information, see {ref}`about-grub2`.

## The bootloader

**Components involved:** GRUB2

The Grand Unified Bootloader (GRUB2) takes over. If you are dual-booting your machine, this is the step where you are asked which OS you want to use (e.g. Ubuntu or Windows).

GRUB2 locates the compressed Ubuntu Linux kernel (`vmlinuz`) and the Initial RAM Filesystem, `initramfs` (sometimes called `initrd.img` for backwards compatibility) on your disk. It loads both of these and hands off execution control to the kernel.

see {ref}`about-grub2` for more details about GRUB2.


## The kernel

**Components involved:** `vmlinuz` and `initramfs`

In Ubuntu, the Linux kernel manages system resources, and is the layer of software between the hardware itself, and the applications run by users. The kernel assigns each application a {ref}`process ID (PID) <process-management>` and actively manages the resources allocated for each process.

During the boot process, after the bootloader is done, the kernel decompresses itself, initializes the CPU cores, and sets up system memory. Since the kernel can't yet read complex storage setups (like encrypted drives or RAID arrays), it mounts `initramfs` as a temporary/ephemeral root filesystem.

Using `initramfs` as a temporary filesystem provides the kernel with the essential components it needs to unlock and mount the real, physical root partition (`/`). After the real root filesystem is mounted, the kernel drops `initramfs` and switches over to the real disk.


(boot-process-init-system)=
## The init system

**Components involved:** `systemd`

The first {term}`userspace` program run by the kernel is `/sbin/init` -- the init system -- which, in Ubuntu, is a symlink to `systemd`.

`systemd` is the system service manager that loads all the necessary foundational processes and tools needed to prepare the user environment. It mounts additional drives that may be listed in `/etc/fstab`, and brings up all system services in parallel (logging, networking, Bluetooth).

At this stage, there is a divergence depending on whether you are loading Ubuntu Desktop or Ubuntu Server.

* For Ubuntu Server, `systemd` targets its default goal to `multi-user.target`, and provides a terminal view to the user.
* For Ubuntu Desktop, `systemd` targets `graphical.target` instead, and after fulfilling the requirements of `multi-user.target`, continues to setting up the graphical user display as outlined below.

See {ref}`systemd-overview` for more details on `systemd` services.

## Display Manager

**Components involved:** `gdm3`

After `systemd` has brought up the foundational services and they are running, it launches the GNOME Display Manager (GDM3).
GDM3 starts the display server (Wayland or X.Org) to handle graphics, and renders the graphical login screen that the user interacts with.


## User Session

**Components involved:** display manager (e.g. GNOME Desktop, KDE, Sway)

At this point, the user is asked to authenticate. After the password has been accepted, the GDM3 hands off control to the user session. It launches the desktop environment, applies the user's personal settings, and starts the {ref}`systemd <systemd-overview>` user session, which can then start systemd user units such as services and timers, etc.


## Process summary

:::{mermaid}
kanban
  step1["<a href='#hardware-initialization'>Hardware initialization</a><br>BIOS/UEFI"]
    PowerOn["System powers on"]
    POST["Power-On Self-Test (POST) runs"]
    UEFIBoot["BIOS/UEFI locates and runs the bootloader"]

  step2["<a href='#the-bootloader'>The bootloader</a><br>GRUB2"]
    GRUBLocates["GRUB2 locates compressed kernel (vmlinuz)"]
    GRUBLocates2["GRUB2 locates initial RAM filesystem (initramfs)"]
    LoadRAM["GRUB2 loads vmlinuz and initramfs into memory"]
    ExecKernel["Transfers execution to kernel"]

  step3["<a href='#the-kernel'>The kernel</a>"]
    uncompress["Kernel decompresses itself, initializes CPU and memory"]
    MountInitramfs["Mounts initramfs as temporary root filesystem"]
    LoadModules["Kernel runs scripts, loads drivers (e.g., storage, encryption)"]
    MountRealRoot["Kernel mounts real root partition ('/') and drops initramfs"]

  step4["<a href='#the-init-system'>The init system</a><br>systemd"]
    ExecInit["Execute '/sbin/init', systemd begins initialization"]
    MountFstab["systemd mounts filesystems listed in '/etc/fstab'"]
    StartServices["systemd starts system services in parallel (Network, logging, Bluetooth, etc.)"]

  step5["<a href='#display-manager'>Display manager</a><br>(Desktop only)"]
    GDMService["Systemd starts the gdm3 service"]
    DisplayServer["GDM starts the Display Server (Wayland or X.Org)"]
    LoginScreen["GDM renders the graphical login screen"]

  step6["<a href='#user-session'>User session</a><br>(Desktop only)"]
    UserEnters["User enters password and authenticates"]
    GDMHandoff["GDM hands off control to the user session"]
    GnomeShell["GNOME Shell desktop environment is launched"]
    PersonalSettings["User settings applied and startup applications launched"]
:::