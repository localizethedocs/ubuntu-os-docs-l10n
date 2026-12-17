Topics: [How-to](../../../_tags/how-to.md) [Desktop](../../../_tags/desktop.md) [Server](../../../_tags/server.md) [Graphics](../../../_tags/graphics.md)

<a id="build-your-own-nvidia-modules-using-the-dkms-package"></a>

# Build your own NVIDIA modules using the DKMS package

By using the Dynamic Kernel Module Support ([DKMS](../../../glossary.md#term-DKMS)) driver package, you can build the NVIDIA driver for the exact kernel that you’re running. This is useful when you’re using a custom kernel or when the standard NVIDIA packages are missing or lagging in release.

#### WARNING
We don’t recommend using the DKMS modules unless you are running a custom kernel for which the prebuilt drivers are not supported. This is because the DKMS drivers are not signed with Canonical’s key and thus do not support Secure Boot.

For most Ubuntu users, we recommend following the more automated [Install NVIDIA drivers](install-nvidia-drivers.md#install-nvidia-drivers) guide instead.

## Types of NVIDIA drivers

We package two types of NVIDIA drivers:

Unified Driver Architecture (UDA) drivers
: These are recommended for the generic desktop use and gaming. They also support computing use cases such as AI and machine learning. You can also find them [on the NVIDIA website](https://www.nvidia.com/en-us/drivers/unix/).

Enterprise Ready Drivers ([ERD](../../../glossary.md#term-ERD))
: These are recommended on servers and for computing tasks. These drivers come from an NVIDIA release branch that’s qualified and supported for longer on data center GPUs. They omit certain desktop-oriented features. Their packages can be recognized by the `-server` suffix. You can read more about these drivers [in the NVIDIA documentation](https://docs.nvidia.com/datacenter/tesla/index.html).

Additionally, Ubuntu provides the **NVIDIA Fabric Manager** and the **NVSwitch Configuration and Query (NSCQ) library**, which you will only need if you have NVSwitch hardware. The Fabric Manager and NSCQ library are only available with the ERDs or `-server` driver versions.

## Install the kernel modules

The general procedure is to install the relevant NVIDIA DKMS package and `linux-headers` to build the kernel modules, and enroll your own key to sign the modules.

1. Install the `linux-headers` metapackage for your kernel flavor (e.g. `generic`, `lowlatency`, etc.):
   `$ ``sudo apt install linux-headers-${LINUX_FLAVOUR}`
2. Check that the headers for your specific kernel were installed by the metapackage:
   `$ ``sudo apt-cache policy linux-headers-$(uname -r)`
3. If the headers for your current running kernel were not installed, install them by specifying the running kernel version:
   `$ ``sudo apt install linux-headers-$(uname -r)`
4. Install the NVIDIA DKMS package for your desired driver series:
   `$ ``sudo apt install nvidia-dkms-${DRIVER_BRANCH}${SERVER}`

   This may automatically guide you through creating and enrolling a new key for Secure Boot.

   Alternatively, you can use `ubuntu-drivers` to automatically select an appropriate DKMS driver branch:
   `$ ``sudo ubuntu-drivers install --include-dkms`

## Install the user-space drivers and the driver libraries

1. After installing the correct kernel modules, install the correct driver metapackage:
   `$ ``sudo apt install nvidia-driver-${DRIVER_BRANCH}${SERVER}`
2. If your system comes with NVSwitch hardware, install Fabric Manager and the NVSwitch Configuration and Query library:
   `$ ``sudo apt install nvidia-fabricmanager-${DRIVER_BRANCH} libnvidia-nscq-${DRIVER_BRANCH}`

## Switch between pre-compiled and DKMS modules

You can switch from the pre-compiled NVIDIA drivers to the DKMS modules or the other way around.

1. Remove all existing NVIDIA packages from your system:
   `$ ``sudo apt --purge remove '*nvidia*${DRIVER_BRANCH}*'`

   If you are unsure which `${DRIVER_BRANCH}` to pick for removal, you might look at the installed nvidia packages and see the different `${DRIVER_BRANCH}` numbers that are present on your system.

   Since `autoremove` will take care of all indirect dependencies, it is sufficient to list those that have been directly installed by using `apt-mark`.
   `$ ``apt-mark showmanual | grep nvidia`
2. Remove any additional packages that may have been installed as a dependency (e.g. the `i386` libraries on `amd64` systems) and which were not caught by the previous command:
   `$ ``sudo apt autoremove`
3. Install new drivers:
   - To install the pre-compiled drivers, refer to [Install NVIDIA drivers](install-nvidia-drivers.md#install-nvidia-drivers).
   - To install the DKMS modules, go back to [Build your own NVIDIA modules using the DKMS package](#build-your-own-nvidia-modules-using-the-dkms-package).
