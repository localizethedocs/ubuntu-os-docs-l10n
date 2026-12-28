---
myst:
  html_meta:
    description: "Explanation of the Linux kernel, which manages an Ubuntu system's resources."
---

```{tags}
Explanation,
System management
```

(what-is-the-linux-kernel)=
# What is the Linux kernel?

The Linux kernel is the primary bridge between your computer's physical hardware (CPU, memory, storage, graphics) and the software applications you run. When an application needs to write a file to disk, allocate memory, or display visuals, it requests the kernel to perform that task. This hardware abstraction allows software to run reliably across thousands of different computer models without requiring custom code for every specific component.

![kernel](/images/kernel.png)

## System protection and kernel isolation

To safeguard system integrity, Ubuntu separates software execution into two distinct environments:

Kernel space (kernel mode)
: Reserved exclusively for the kernel and core system hardware routines. Code running here has unrestricted hardware access.

User space (user mode)
: Where everyday applications (browsers, text editors, background services) run with restricted access.

This isolation prevents application crashes in user space from bringing down your entire computer, as the kernel safely terminates failing processes without disrupting the rest of the system.


## Adding features with kernel modules

Kernel modules are dynamic pieces of code that load into the kernel on demand, acting like plug-and-play device drivers. Rather than building support for every piece of hardware on earth directly into one large kernel file, Ubuntu uses modules to load drivers—such as Wi-Fi chips, specialized file systems, or GPUs—only when that hardware is physically connected or required by the system.

Kernel modules act like dynamic device drivers, extending kernel functionality without requiring a system reboot or custom kernel build. On boot, Ubuntu automatically detects installed hardware and auto-loads the appropriate modules along with their required dependencies.

Administrators can also:

Load or remove modules
: Use {manpage}`modprobe <modprobe(8)>` to insert or unload optional modules at runtime.

Configure module behavior
: Customize module parameters or blocklist specific drivers by creating configuration files in `/etc/modprobe.d/` (see {manpage}`modprobe.d(5)`).


## Ubuntu kernel release tracks

Long Term Support (LTS) releases of Ubuntu offer two kernel variants depending on whether you prioritize long-term predictability or modern hardware support:

General Availability (GA)
: Shipped by default on Ubuntu Server. The GA kernel stays on the same kernel version throughout its 5-year support lifecycle, receiving only critical security and stability patches (extended by [Ubuntu Pro](https://ubuntu.com/pro) to 10/15 years).

Hardware Enablement (HWE)
: The opt-in HWE kernel continuously updates to newer kernel versions backported from later Ubuntu releases to ensure new laptops, processors, and graphics hardware work out of the box (After the next LTS is available the HWE kernel stays and from here also is fully supported in the 5/10/15 years pattern). Selected by default on later Ubuntu point releases to ensure the install media can run on the widest available set of hardware out there.


## How Ubuntu maintains the kernel

While upstream kernel development is led by a global open-source community, Canonical's dedicated Kernel Team builds and maintains the specific kernel builds used in Ubuntu. Canonical tests kernel releases against certified vendor hardware, integrates security fixes, and delivers updates via standard system package updates or seamless hot-patching via Canonical Livepatch.


## Using HWE kernels to test alternate versions

In this section we show how to install and boot into the HWE kernel to compare multiple supported kernel versions via the GRUB boot menu.

:::{note}
This is a supported and safe way to test newer kernel versions, without manually downloading `.deb` files or using unsupported kernels from the Ubuntu Mainline PPA repository. The Mainline PPA provides upstream Linux kernel builds maintained by Canonical for testing purposes. These kernels are **not officially supported**, receive no security updates, and are **not integrated with the Ubuntu kernel stack**. They are intended for developers, hardware debugging, and regression testing only.
:::

Check the currently running kernel version, which should show something like `7.0.0-XX-generic` (the default GA kernel on Ubuntu 26.04 LTS):

```{terminal}
uname -r
```

To install the latest HWE kernel available for Ubuntu 26.04 LTS, run the following:

```{terminal}
sudo apt update && sudo apt install --install-recommends linux-generic-hwe-26.04
```

The system now has two bootable kernel versions. To list the installed kernel packages, run:

```{terminal}
dpkg --list | grep linux-image

ii  linux-image-7.0.0-30-generic     7.0.0-30.30    amd64    Signed kernel image generic
ii  linux-image-generic-hwe-26.04    7.0.0-30.30    amd64    Generic Linux kernel image
```

You should see your installed kernel image(s) and the HWE metapackage (`linux-image-generic-hwe-26.04`).

:::{note}
Note that if you are running this soon after a new LTS has been released, the HWE kernel version may initially be the same as the GA kernel. The HWE stack only provides newer kernels once the first point release (e.g. 26.04.1) backports one from a later interim release.
:::

By default, the most recently installed kernel is selected for booting. During boot, press a key when prompted to display the GRUB menu. Select your desired kernel version from the list.

:::{note}
If you want to know more about the HWE release cycle and supported kernel versions check [Ubuntu Kernel Lifecycle](https://ubuntu.com/kernel/lifecycle)
:::


## Further reading

Find more information about:

- [The Linux kernel in general](https://kernel.org/)
- [The Ubuntu kernel in particular](https://ubuntu.com/kernel/docs/)
- [The different optimized Ubuntu kernel variants](https://discourse.ubuntu.com/t/ubuntu-server-gazette-issue-10-the-unbelievable-number-of-supported-kernels-in-ubuntu/73765)
