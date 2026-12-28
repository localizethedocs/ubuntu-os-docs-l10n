(reference)=
# Reference

These documents provide technical information such as cheat sheets, specifications, APIs and architecture overviews.

:::{toctree}
:titlesonly:
:hidden:

hardware/index
storage/index
command-line/index
system-utilities/index
Security architecture <security-architecture/index>
Graphical interface <graphical-interface/index>
High Availability <high-availability/index>
:::

## Hardware

Ubuntu manages your hardware and comes with certain hardware requirements.

* {ref}`system-requirements`

## Storage

Different storage management layers can be stacked on a disk.

* {ref}`advanced-disk-setup-features`
* {ref}`hardware-backed-disk-encryption-requirements`
* {ref}`bitlocker-during-ubuntu-installation`
* {ref}`intel-rst-during-ubuntu-installation`

## Command line

The terminal and the command line that runs inside it are the primary interfaces to manage Ubuntu Server.

* {ref}`cli-cheatsheet`
* {ref}`terminal-multiplexers`

## System utilities

Text-based utilities that run on the command line provide various functionality to users and system administrators.

* {ref}`sudo-rs`
* {ref}`pam-motd`

## Security

This section describes the security architecture of Ubuntu: its trust
boundaries, the mechanisms that protect them, and which of those mechanisms are
enabled by default.

* {ref}`security-architecture`

## Graphical interface

The GNOME desktop environment is the standard graphical interface on Ubuntu Desktop.

* {ref}`keyboard-navigation-shortcuts`
* {ref}`orca-structural-navigation-commands`
* {ref}`orca-preferences`
* {ref}`at-spi-dbus-xml-interfaces`

## High Availability

The Ubuntu High Availability stack is based on Corosync and Pacemaker, with fence agents for node isolation and OCF resource agents for service control.

* {ref}`pacemaker-resource-agents`
* {ref}`pacemaker-fence-agents`
* {ref}`migration-from-crmsh-to-pcs`
