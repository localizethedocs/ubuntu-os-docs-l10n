<a id="reference"></a>

# Reference

These documents provide technical information such as cheat sheets, specifications, APIs and architecture overviews.

## Hardware

Ubuntu manages your hardware and comes with certain hardware requirements.

* [System requirements](hardware/system-requirements.md#system-requirements)

## Storage

Different storage management layers can be stacked on a disk.

* [Advanced disk setup features](storage/advanced-disk-setup-features.md#advanced-disk-setup-features)
* [Hardware-backed disk encryption requirements](storage/hardware-backed-disk-encryption-requirements.md#hardware-backed-disk-encryption-requirements)
* [BitLocker during Ubuntu installation](storage/bitlocker-during-ubuntu-installation.md#bitlocker-during-ubuntu-installation)
* [Intel RST during Ubuntu installation](storage/intel-rst-during-ubuntu-installation.md#intel-rst-during-ubuntu-installation)

## Command line

The terminal and the command line that runs inside it are the primary interfaces to manage Ubuntu Server.

* [Command-line cheat sheet](command-line/cli-cheatsheet.md#cli-cheatsheet)
* [Terminal multiplexers](command-line/terminal-multiplexers.md#terminal-multiplexers)

## System utilities

Text-based utilities that run on the command line provide various functionality to users and system administrators.

* [sudo-rs](system-utilities/sudo-rs.md#sudo-rs)
* [pam_motd](system-utilities/pam-motd.md#pam-motd)

## Security

This section describes the security architecture of Ubuntu: its trust
boundaries, the mechanisms that protect them, and which of those mechanisms are
enabled by default.

* [System architecture from a security perspective](security-architecture/index.md#security-architecture)

## Graphical interface

The GNOME desktop environment is the standard graphical interface on Ubuntu Desktop.

* [Keyboard navigation shortcuts](graphical-interface/keyboard-navigation-shortcuts.md#keyboard-navigation-shortcuts)
* [Orca Structural Navigation commands](graphical-interface/orca-structural-navigation-commands.md#orca-structural-navigation-commands)
* [Screen reader preferences](graphical-interface/orca-preferences/index.md#orca-preferences)
* [AT-SPI DBus XML interfaces](graphical-interface/at-spi-dbus-xml-interfaces/index.md#at-spi-dbus-xml-interfaces)

## High Availability

The Ubuntu High Availability stack is based on Corosync and Pacemaker, with fence agents for node isolation and OCF resource agents for service control.

* [Pacemaker resource agents](high-availability/pacemaker-resource-agents.md#pacemaker-resource-agents)
* [Pacemaker fence agents](high-availability/pacemaker-fence-agents.md#pacemaker-fence-agents)
* [Migration from crmsh to pcs](high-availability/migration-from-crmsh-to-pcs.md#migration-from-crmsh-to-pcs)
