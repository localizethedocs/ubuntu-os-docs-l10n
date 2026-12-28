---
myst:
  html_meta:
    description: How to view, signal, and prioritise Linux processes on Ubuntu Server, use job control, and schedule tasks with cron and at.
---

```{tags}
How-to,
Server,
System management
```

(process-management)=
# Process management

Starting with init, everything your computer does is a process. Some people call these "jobs" or "units". Your init system, {ref}`systemd <systemd-overview>`, tracks each process using a **Process ID (PID)** number that gets assigned when the process begins.

In Linux, almost everything is treated as a file. Every running process has its own numerical subdirectory, named using its PID, found in `/proc/[PID]`, the `procfs` pseudo filesystem. Information about the process is stored in files and subdirectories of that `[PID]` directory.


## List running processes

Executing the {manpage}`ps <ps(1)>` command displays a list of processes running in your current terminal. That tends to be a short list, and it includes the `ps` command itself:

```{terminal}
ps

 PID TTY          TIME CMD
2469 pts/0    00:00:00 bash
2501 pts/0    00:00:00 ps
```

The list includes:

- **`PID`**: the process ID
- **`TTY`**: the terminal associated with the command
- **`TIME`**: total CPU usage time
- **`CMD`**: the command executable name

:::{note}
In the `CMD` column, you may see entries inside square brackets (as in the next example). These are kernel threads, rather than user space processes.
:::

Using the `-ef` flags lists all processes but with detailed information:

```{terminal}
ps -ef

UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 Aug26 ?        00:00:07 /usr/lib/systemd/systemd --s
root           2       0  0 Aug26 ?        00:00:00 [kthreadd]
root           3       2  0 Aug26 ?        00:00:00 [pool_workqueue_release]
root           4       2  0 Aug26 ?        00:00:00 [kworker/R-rcu_gp]
[...]
```

The returned list can be overwhelming (so it's truncated here for brevity), but you can pipe the list through `grep` when searching for something specific in the output:

```{terminal}
ps -efww | grep firefox

user      42764    4532 20 10:31 ?        01:19:46 /snap/firefox/8929/usr/lib/firefox/firefox
user      42826    4334  0 10:31 ?        00:00:00 /snap/firefox/8929/usr/lib/firefox/crashhelper 42764 9 /tmp/ 11 20260915102548
user      42917   42764  0 10:31 ?        00:00:00 /snap/firefox/8929/usr/lib/firefox/firefox -contentproc -ipcHandle 0 -signalPipe 1 -initialChannelId {16797a37-5f00-4ab2-b776-be944f2490da} -parentPid 42764 -greomni /snap/firefox/8929/usr/lib/firefox/omni.ja -appomni /snap/firefox/8929/usr/lib/firefox/browser/omni.ja -appDir /snap/firefox/8929/usr/lib/firefox/browser 1 forkserver
```

Using the `-ww` flag in addition to `-ef` enables long commands and line wrapping -- without `-ww` the output gets truncated at the terminal line end (which may be preferred in some circumstances).

Alternatively, you can list all the processes of a specific command or daemon:

```{terminal}
ps -C systemd

 PID TTY          TIME CMD
   1 ?        00:00:07 systemd
1353 ?        00:00:00 systemd
```

:::{note}
Daemons are continuously running background processes, not connected to any terminal. Most of them are processes with names ending in `d`. For example, **`cron`** which runs processes on a schedule, or **`sshd`**, which accepts remote shell connections.
:::

Perhaps even more useful is the {manpage}`top <top(1)>` command, which provides a constantly updated display of the running processes. By default, the list is ordered by which processes are using the most CPU cycles. Since the PID is listed with each entry in the `top` display, it's easy to find processes that are behaving badly.

```{terminal}
top -s

top - 10:18:42 up 21:17,  2 users,  load average: 0.14, 0.10, 0.09
Tasks: 105 total,   1 running, 104 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.7 sy,  0.0 ni, 99.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st 
MiB Mem :    950.7 total,    254.9 free,    183.2 used,    538.9 buff/cache     
MiB Swap:      0.0 total,      0.0 free,      0.0 used.    767.5 avail Mem 

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND  
   2556 root      20   0       0      0      0 I   0.3   0.0   0:00.02 kworker+ 
      1 root      20   0   25444  16612  11808 S   0.0   1.7   0:07.07 systemd  
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.03 kthreadd 
      3 root      20   0       0      0      0 S   0.0   0.0   0:00.00 pool_wo+ 
[...]
```

Use the {kbd}`Q` key to exit.

:::{note}
`top` is the classic built-in monitor, but from Ubuntu 24.04 LTS onwards, the popular alternative {manpage}`htop(1)` is now also installed by default.
:::


## Stop a process

Stopping a foreground process that's running in your terminal is done using the standard {kbd}`Ctrl` + {kbd}`C`. By comparison, background processes are less straightforward to stop. First you need to find the PID for the process you want to stop.

Once you know the PID of a process, you can use the {manpage}`kill <kill(1)>` command to send a signal to the process:

```{terminal}
kill <PID>
```

Used by itself, `kill` sends a signal to terminate the process cleanly, including flushing data, cleaning up memory, and closing the PID. There are also optional flags you can use, typically used in an order like this:

- `kill / kill -15` - sends a SIGTERM for clean shutdown of the process
- `kill -2` - sends a SIGINT to interrupt the process, as with `Ctrl+C`
- `kill -9` - sends a SIGKILL, which is a last resort

This list is by no means exhaustive. For more options, refer to the {manpage}`kill(1)` manual page.

As an alternative, you can use {manpage}`pgrep <pgrep(1)>` and {manpage}`pkill <pkill(1)>` to find and terminate processes using their process name, instead of the PID. For example `pgrep firefox` will return the PID of the Firefox process. Adding the `-a` flag (equivalent to `--list-all`) also provides the full command line:

```{terminal}
pgrep -a firefox

6167 /snap/firefox/8929/usr/lib/firefox/firefox
```

You can also run `pkill firefox` to terminate the Firefox process. Adding the `-e` flag (equivalent to `--echo`) will additionally show the display name and PID of the process to be ended:

```{terminal}
pkill -e firefox

firefox killed (pid 6167)
```


## Background and foreground processes

**Foreground processes**
: When you enter a command in a terminal, the program has control over the terminal session and you can only interact directly with that program. This is called running a process, or job, in the foreground.

**Background processes**
: Run jobs in the background by appending an `&` to the end of the command when you run it:
  ```{terminal}
  <program_name> &
  ```
  When you do, the terminal will output the job number in brackets followed by the PID.
  ```{terminal}
  :output-only:
  [1] 18531
  ```
  The job is running in the background, and you are not actively interacting with it. Note that if you close the terminal window, it will kill remove any running processes. To leave a process running across sessions, use a {ref}`terminal multiplexer <terminal-multiplexers>` like `tmux`, or use a {ref}`systemd service <manage-units-with-systemctl>`.

**List running processes**
: To list your user's running jobs, use the {manpage}`jobs <jobs(1)>` command. The command has some useful parameters:
  - **`-l`** includes the PIDS in the list
  - **`-r`** lists only running jobs
  - **`-s`** lists only stopped jobs

**Move from foreground to background**
: If you run a job from the terminal and it takes a long time to complete, you may want to switch the job to the background so that you can do other things while you wait. To do this, use {kbd}`Ctrl` + {kbd}`Z`, which will suspend the job. Then use the {manpage}`bg <bg(1)>` command to move it to the background. 

**Move from background to foreground**
: When you are ready to interact with a background job, use the {manpage}`fg <fg(1)>` command. By default, this restores the most recent background job to the foreground. If you have multiple background jobs running and want to restore a specific job, use the job number, e.g. `fg %3`.

**End a background job**
: To kill a specific background job without restoring it to the foreground, either use `kill` with the PID of the job, or use the job number from the jobs list (e.g. `kill %2`).


## Process priority

Some processes may be more important to you than others. For any specific process, you can tell the kernel to increase or decrease the priority of that processes, which changes the percentage of CPU time allocated to it. This is most useful when dealing with multiple concurrent processes.

By default, all processes start with a priority of 0 (zero). The range of priority settings available goes from **-20**, the
highest priority, to **19**, the lowest priority.

To start a new process using a non-default priority setting, use the {manpage}`nice <nice(1)>` command:

```{terminal}
nice -n 19 <command_name>
```

The number after `-n` sets the priority for the command you run. In this example, the process is being run with the
lowest priority.


### Change the priority

To change the priority of a running process, first look up the PID of the process. Then, use the {manpage}`renice <renice(1)>` command:

```{terminal}
renice -10 -p 19365
```

Here, the priority of the process with PID 19365 is increased to `-10` and will now have higher priority access to system CPU resources.

You can also use `renice` to change the priority of all processes owned by a specific user or group. If we have a particular user hogging all the system resources (`naughty_user`), we can reduce their priority:

```{terminal}
renice 15 -u naughty_user
```

and give preference instead to the `website` group:

```{terminal}
renice -18 -g website
```

(schedule-processes)=
## Schedule processes with `cron`

There are times when you want to run a process, but not right now, such as a backup script or CPU-intensive calculation that you don't want to run while other users are logged in. You can schedule processes to run at more convenient times, such as the middle of the night.

Use {manpage}`cron <cron(8)>` when you want to run the same task on a regular basis. `cron` is a daemon, started by the init process, which reads a configuration file and runs any job listed in that file at the times specified. There are multiple ways to schedule a **`cron` job**.


### As an individual user

Individual users can schedule their jobs using `crontab -e`, which opens their **`crontab` file**. By using this command, edits to the user's `cron` jobs are checked for syntax before saving. `crontab` files are not intended to be edited directly, but only via the {manpage}`crontab <crontab(5)>` command.

The `crontab` file defines one job per line, using the following information about when and what to run, in this order:

```text
# m h dom mon dow command
```

- `m`: Minute
- `h`: Hour
- `dom`: Day of the month
- `mon`: Month
- `dow`: Day of the week
- `command`: Command to run

The default example given in the `crontab` file itself is useful to see the format, in this case running a backup of all user accounts at 5 a.m. on the same day each week:

```text
0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
```

### System and root jobs

For system jobs, an admin can place a script or executable in one of these directories:

```{terminal}
:output-only:
/etc/cron.daily
/etc/cron.hourly
/etc/cron.monthly
/etc/cron.weekly
```

The `/etc/crontab` file for the system is configured to check each of these directories on the frequency shown and run
the contents.


## Schedule jobs using `at`

You can schedule a job (or many jobs) to run once using the {manpage}`at <at(1)>` command. This differs from `cron`, which is used to schedule something repeatedly -- every day, hour, week, etc.

To use `at`, you must tell it the time you want your task to run, either relative to the current moment:

```{terminal}
at now + 7 hours
```

Or as a specific time:

```{terminal}
at HH:MM
```

An `at>` prompt then appears, and whatever you type (until you exit using {kbd}`Ctrl` + {kbd}`D`) will be used as your scheduled task.

Use `atq` to list your scheduled jobs. This lists the job number, the scheduled date and time, the queue identifier, and the username under which the job will run.

```{terminal}
atq

1 Wed Apr 20 11:22:00 2026 a user
```

Use `atrm` and the job number to remove a scheduled job.

```{terminal}
atrm 2
```


## Further reading

Manual pages referenced in this page:

* Finding PIDs: {manpage}`ps(1)` and {manpage}`top(1)`
* End a process: {manpage}`kill(1)`
* List running jobs: {manpage}`jobs(1)`
* Background and foreground: {manpage}`bg` and {manpage}`fg`
* {manpage}`nice(1)` and {manpage}`renice(1)`
* Regular scheduling with {manpage}`cron(8)` and {manpage}`crontab(5)`
* One-off scheduling with {manpage}`at(1)`