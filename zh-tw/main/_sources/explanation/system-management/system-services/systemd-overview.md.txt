---
myst:
  html_meta:
    description: Explanation of systemd, Ubuntu's default init system, covering units, unit files, and using systemctl to inspect and manage them.
---

```{tags}
Explanation,
System management
```

(systemd-overview)=
# Systemd overview

[Systemd](https://systemd.io) is a system and service manager for Linux operating systems. It manages various aspects of the system state, including; logged-in users and system accounts, virtual machines and containers, and runtime directories. It also includes several daemons for managing network configuration, time synchronization, log forwarding and name resolution.

## Systemd in the boot process

Systemd is the {ref}`default init system <boot-process-init-system>` in Ubuntu. This makes it the first userspace program run by the kernel during the boot process -- as the first process, it is given a Process ID ({term}`PID`) of 1.

As the init system, systemd is responsible for bringing up and maintaining all subsequent processes. It starts up target services in parallel while respecting their dependency requirements, and supports automatic starting via socket activation, {term}`D-Bus` and more. It offers on-demand starting of daemons, keeps track of processes using Linux control groups, and maintains mount and auto-mount points.

To store output logs of services, systemd provides the {ref}`journald logging daemon <system-logging>`. Many other basic system configuration tools are included, like `systemd-hostnamed` for the host name, time synchronization (`systemd-timedated`), and network management (`systemd-networkd`). For more details, see the {manpage}`systemd(1)` and related manual pages.


## Units

Units represent general system resources that can be managed by systemd, such as devices, mounts, services, sockets, timers, etc. A unit is started if (and when) another unit depends on it. During the boot process, systemd starts a "root unit" that subsequently expands its dependencies as processes are brought up.


### Unit types

Units are similar to services, but encompass much more; they can be used to abstract services, network resources, devices, filesystem mounts, and isolated resource pools. Units are separated according to function, which makes it easier to enable, disable, or extend functionality without changing the core behavior of the unit.

Each unit can have a type-specific section, such as `*.service` for a service unit. Unit types include (but are not limited to):

* `*.service`: System services ({manpage}`systemd.service(5)`)
* `*.socket`: Socket-activated services ({manpage}`systemd.socket(5)`)
* `*.mount`: Filesystem mount points ({manpage}`systemd.mount(5)`)
* `*.timer`: Scheduled tasks ({manpage}`systemd.timer(5)`)
* `*.target`: Grouping and dependency management ({manpage}`systemd.target(5)`)

:::{seealso}
For a full reference on available units, file types, and syntax, see the {manpage}`systemd.unit(5)` manual pages.
:::


### Unit definition files

Units are defined in plain-text `.ini`-style files that can be found in `/etc/systemd/system` (your configuration preferences and custom units) or `/lib/systemd/system` (from installed packages), and their subdirectories. These files contain information about the unit, how it should be run, and any dependencies it has. For a unit to start during boot, it must be a dependency of an existing boot target, beginning with the initial root unit, `default.target`.

When systemd is run as a system instance, it interprets the configuration file `/etc/systemd/system.conf` and the files in the `/etc/systemd/system.conf.d directory`. When run as a user instance, it interprets the configuration file `user.conf` and the files in `user.conf.d` directories. 

The following example defines a service **foo**, in a file named `/lib/systemd/system/foo.service`:

```ini
[Unit]
Description=Unit that runs the foo daemon
Documentation=man:foo(1)
[Service]
Type=simple
ExecStartPre=/usr/bin/mkdir -p ${statedir}
ExecStart=/usr/bin/foo-daemon --arg1 "hello world" --statedir ${statedir}
[Install]
WantedBy=multi-user.target
```


### Customizing units

Systemd unit files that are built into packages can be found in `/lib/systemd/system/<unit_name>.service`, but they can be overridden by creating override files in the `/etc/systemd/system/<unit_name>.service.d/` directory. These file names must end in `.conf`.

A more comfortable way to edit such overrides is using `systemctl`:

```{terminal}
sudo systemctl edit <unit_name>
```

This command opens a drop-in override file for the service under `/etc/systemd/system/<unit_name>.service.d/`, allowing customizations without editing the base unit. We can also use `edit --full` to replace the whole unit.

The full, merged content of a unit file, including any overrides, can be viewed using:

```{terminal}
systemctl cat <unit_name>
```

This is especially useful for inspecting how a unit is built and which parts have been customized.


## Next steps

* {ref}`manage-units-with-systemctl`