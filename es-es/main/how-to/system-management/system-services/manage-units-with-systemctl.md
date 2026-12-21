Topics: [How-to](../../../_tags/how-to.md) [System management](../../../_tags/system-management.md)

<a id="manage-units-with-systemctl"></a>

# Manage systemd units with systemctl

Once a [systemd unit file](../../../explanation/system-management/system-services/systemd-overview.md#systemd-overview) (such as a service) exists, you can straightforwardly control its behavior using `systemctl`. For example, `systemctl start <unit>` starts the specified unit.

## systemctl commands

The following `systemctl` commands are available:

| Command                              | Description                                                  |
|--------------------------------------|--------------------------------------------------------------|
| `sudo systemctl start <unit>`        | Starts the unit immediately (not on reboot)                  |
| `sudo systemctl stop <unit>`         | Stops the running unit                                       |
| `sudo systemctl restart <unit>`      | Restarts the unit (if running), or starts it (if stopped)    |
| `sudo systemctl reload <unit>`       | Reloads the unit’s config without stopping it (if supported) |
| `sudo systemctl enable <unit>`       | Enables the unit to start automatically at boot              |
| `sudo systemctl disable <unit>`      | Prevents the unit from starting at boot                      |
| `systemctl show <unit>`              | View all the low-level information about the unit            |
| `systemctl status <unit>`            | Shows status, recent logs, and active state info             |
| `systemctl is-enabled <unit>`        | Checks whether the unit is enabled to start at boot          |
| `systemctl cat <unit>`               | Inspect the full configuration of the unit                   |
| `systemctl list-dependencies <unit>` | Explore how a unit relates to other components               |
| `systemctl --user restart <unit>`    | Apply a change to your user account                          |

By default, invoking `systemctl` (and `journalctl`) applies the `--system` flag, so that changes are applied system-wide. If you add the `--user` flag, you are managing services tied to your specific user account, which requires no root privileges.

For a full list and description of the commands available through `systemctl`, refer to the  manual page.

## Manage services

To list all units that are services, run the following command:

`user@host:~$ ``systemctl list-units --type=service`

To restrict that list to only the running services:

`user@host:~$ ``systemctl list-units --type=service --state=running`

You can also look for services that contain a specific name, for example to find services related to `ssh`:

`user@host:~$ ``systemctl -a | grep ssh`

To view the current status of a service, such as the `ssh.service`:

`user@host:~$ ``sudo systemctl status ssh.service`

To manually start the `ssh.service` process:

`user@host:~$ ``sudo systemctl start ssh.service`

To inspect the full configuration of the `ssh` service (including any customizations):

`user@host:~$ ``systemctl cat ssh.service`

One can also explore how a unit relates to other components in the system using `systemctl list-dependencies`:

`user@host:~$ ``systemctl list-dependencies ssh.service`

This command displays the **unit dependency tree**, listing other units it either “Requires” (the unit cannot start without the dependency) or “Wants” (the dependency is desirable but not mandatory). It shows all systemd units the `ssh.service` depends on, such as sockets, D-Bus interfaces, or networking targets.

You can also add `--reverse` to see the reverse dependencies, i.e., which units depend on the given one:

`user@host:~$ ``systemctl list-dependencies --reverse ssh.service`

To view all the low-level information about the unit, use `show`:

`user@host:~$ ``systemctl show ssh.service`

## Diagnose problematic units

The `systemctl --failed` command shows a list of systemd units (typically services) that have failed to start or run properly:

`user@host:~$ ``systemctl --failed`

The `systemd-analyze blame` command is particularly useful for checking which services are CPU hogs:

`user@host:~$ ``systemd-analyze blame`

To stop a currently running process, for example, `ssh.service` (which will close any running `ssh` instances):

`user@host:~$ ``sudo systemctl stop ssh.service`

## Create a custom service

It is possible to create custom systemd services. In this example we will create a simple one.

First, we create the script that will be our service:

`user@host:~$ ``touch /usr/local/bin/my-custom-service.sh`

Add the following contents to the file:

`user@host:~$ ``#!/bin/bash`
```text
DATE=$(date '+%Y-%m-%d %H:%M:%S')
echo "Service started at ${DATE}"

while :
do
  echo "Service is running...";
  sleep 30;
done
```

Then make it executable:

`user@host:~$ ``sudo chmod +x /usr/local/bin/my-custom-service.sh`

Next, create the unit configuration file in `/etc/systemd/system/myservice.service` and add the following contents to define it:

`user@host:~$ ``[Unit]
> Description=This is an example of a simple systemd service.`
```text
[Service]
Type=simple
ExecStart=/bin/bash /usr/local/bin/my-custom-service.sh

[Install]
WantedBy=multi-user.target
```

Then we must give the file permissions:

`user@host:~$ ``sudo chmod 644 /etc/systemd/system/myservice.service`

The service is now ready for us to interact with

#### NOTE
Custom systemd service unit files should be created under `/etc/systemd/system/`.

This directory is intended for user-defined or manually-managed units. By contrast, `/lib/systemd/system/` is reserved for unit files installed by system packages. Keeping your custom units in `/etc` ensures they are not overwritten or affected by system updates, and helps maintain a clear separation between system-provided and user-defined configurations.

## On-demand processes

In modern Ubuntu systems, **systemd timers** are the preferred method for scheduling tasks, whether they’re [recurring (like cron jobs) or one-time (like at)](../process-management.md#schedule-processes). Timers are native to systemd and integrate with other units and [logging tools like journalctl](system-logging.md#system-logging).

A timer unit triggers a corresponding service unit at a scheduled time or under specific conditions. This is ideal for:

* Running scripts or jobs at boot
* Scheduling weekly/monthly tasks
* Delaying services until idle

For example, to set the timer to run a job every week, edit the `/etc/systemd/system/foo.timer` file to add the following:

```ini
[Unit]
Description=Run foo weekly

[Timer]
OnCalendar=weekly
Persistent=true

[Install]
WantedBy=timers.target
```

Then, specify what job should be run by adding the following to the `/etc/systemd/system/foo.service` file:

```ini
[Unit]
Description=Job that does something

[Service]
ExecStart=/usr/local/bin/foo-script.sh
```

Next, we need to enable the timer:

`user@host:~$ ``sudo systemctl enable --now foo.timer`

We can also view all timers:

`user@host:~$ ``systemctl list-timers`

Timers like `OnCalendar=` and `OnBootSec=` allow time-based execution. But systemd also supports event-based activation, reacting to conditions like:

* File or directory changes (`PathExists=`, `PathModified=`)
* Network availability
* Device presence
* User logins

This makes it ideal for on-demand process activation even outside of regular time-based scheduling.

While systemd timers are preferred, Ubuntu also includes traditional tools for scheduled jobs:

* `cron`: run recurring jobs on a schedule
* `at`: run a one-time job at a specified time
* `batch`: run a job when system load permits
* `atq`: view pending jobs
* `atrm`: remove scheduled jobs

For more details on using these tools, refer to our [Schedule processes with cron](../process-management.md#schedule-processes) sections.

## Troubleshooting systemd

To print a list of all running units, ordered by the time they took to initialize, you can use the `systemd-analyze blame` command. The information this command provides can be used to optimize boot-up times.

The output may be misleading at first, since the initialization of one service might be slow because it’s waiting for the initialization of another service to complete. To solve this limitation and view the time-critical dependency tree and identify such bottlenecks, use:

`user@host:~$ ``systemd-analyze critical-chain`

One can also print an SVG graphic detailing which system services have been started, and at what time, highlighting the time they spent on initialization, you can use the `systemd-analyze plot` command:

`user@host:~$ ``systemd-analyze plot > plot.svg`

Which would look like this example from a virtual machine (truncated, as the real image can be quite long!):

![systemd initialization graph](images/systemd-initialization.png)
