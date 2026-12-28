```{tags}
Index,
Virtualization
```

(virtualization)=
# Virtualization and containers on Ubuntu

Virtualization lets you run multiple isolated systems on a single machine. This section covers virtual machines, containers and the tooling to manage them.


## Virtual machines

Create and run full virtual machines using tools such as Multipass, QEMU and libvirt.

:::{toctree}
:maxdepth: 1

virtual-machines/index
:::


## Containers

Run lightweight, portable containers with technologies such as LXD and Docker.

:::{toctree}
:maxdepth: 1

containers/index
:::


## VM tooling

Tools for managing virtual machines, including libvirt, virt-manager and confidential computing options.

:::{toctree}
:maxdepth: 1

vm-tooling/index
:::

## Virtual GPU

A virtual GPU (vGPU) partitions a physical GPU to enable GPU-accelerated workloads in virtualized environments.

:::{toctree}
:titlesonly:

vGPU with QEMU/KVM <gpu-virtualization-with-qemu-kvm>
:::
