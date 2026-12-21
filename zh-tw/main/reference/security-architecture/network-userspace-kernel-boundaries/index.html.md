<a id="network-userspace-kernel-boundaries"></a>

# Network, userspace, and kernel boundaries

This page looks at the two upper (see [Layered defense-in-depth architecture](https://ubuntu.com/server/docs/reference/security-architecture/defense-in-depth-layers/#layered-defense-in-depth-architecture)) boundaries in more detail: where network
input enters userspace, and where userspace processes request services from
the kernel. It shows how Ubuntu validates untrusted input and mediates
privilege transitions at each boundary, in three steps: from the network to a
service, from an unprivileged user to privileged actions, and from a process
to the kernel.

The diagrams on this page follow the
[diagram conventions](index.md#security-architecture-legend). To go to the
explanation of a box, select the box in the diagram.

<a id="security-architecture-network-boundary"></a>

## Network to userspace

Three main mechanisms - packet filtering, encrypted and authenticated access and service sandboxing - protect the path from the network to a service.

Other pages describe further elements of this diagram. See [Untrusted network peers](system-context.md#security-architecture-network-peers).

<a id="security-architecture-packet-filtering"></a>

### Packet filtering

Netfilter processes every packet in the kernel before a service receives it.
Rules defined with  or `ufw` can drop or limit traffic. TCP
SYN cookies keep services reachable during SYN flood attacks. See
[SYN cookies](https://documentation.ubuntu.com/security/security-features/network/syn-cookies/).

<a id="security-architecture-encrypted-access"></a>

### Encrypted and authenticated access

OpenSSH and Transport Layer Security (TLS) libraries protect remote sessions
and service traffic. Ubuntu configures these libraries to reject legacy
protocol versions and weak algorithms. See [Cryptography](https://ubuntu.com/server/docs/explanation/cryptography/#explanation-cryptography).

<a id="security-architecture-service-sandboxing"></a>

### Service sandboxing

Network-facing services usually run as `systemd` units. The unit file can
declare the dropping privileges and thereby have systemd restrict the service,
for example with a dedicated user, `NoNewPrivileges=`, `ProtectSystem=`, and
system call filters. See .

<a id="security-architecture-privilege-boundary"></a>

## Privilege elevation and authentication

Three components mediate the transition from an unprivileged user or service
to privileged actions.

Other pages describe further elements of this diagram. See [Users and administrators](system-context.md#security-architecture-users).

<a id="security-architecture-pam"></a>

### PAM

Login services, such as the console login, SSH, and the display manager, use
 to authenticate users, check account restrictions, and set up
sessions. PAM modules add multi-factor authentication, smart cards, or network
identity providers if you configure them. See
[Two factor authentication with TOTP/HOTP](../../how-to/security/ssh/two-factor-authentication-with-totp-or-hotp.md#two-factor-authentication-with-totp-or-hotp),
[Smart card authentication](../../how-to/authentication/smart-card-authentication.md#smart-card-authentication), and the
[authd documentation](https://documentation.ubuntu.com/authd/).

<a id="security-architecture-sudo-rs"></a>

### `sudo-rs`

`sudo-rs` lets authorized users run commands as root with their own
credentials. The root account has no usable password by default. See
[User management](../../how-to/security/user-management.md#user-management) and [sudo-rs](../system-utilities/sudo-rs.md#sudo-rs).

#### NOTE
Ubuntu 24.04 LTS uses `sudo` instead of `sudo-rs` by default.

<a id="security-architecture-polkit"></a>

### polkit

polkit lets privileged daemons decide whether an unprivileged caller may
perform an action, such as mounting a disk or changing network settings. See
.

<a id="security-architecture-syscall-boundary"></a>

## Userspace to kernel

Every request from a userspace process to the kernel passes through the system
call interface. The kernel validates the arguments of each system call, and
copies data from and to process memory only through dedicated functions, such
as `copy_from_user()`, which check that the memory belongs to the calling
process. The kernel then applies the following checks.

Other pages describe further elements of this diagram. See [Userspace](defense-in-depth-layers.md#security-architecture-layer-userspace).

<a id="security-architecture-seccomp"></a>

### seccomp-bpf

seccomp-bpf rejects system calls that the process’s filter does not allow.
`snapd`, `systemd`, and many applications install filters. See
[seccomp filtering](https://documentation.ubuntu.com/security/security-features/privilege-restriction/#seccomp-filtering)
and .

<a id="security-architecture-dac"></a>

### Discretionary access control and capabilities

The kernel checks the process’s user and group IDs against file permissions
and  entries, and checks  for
privileged operations.

<a id="security-architecture-apparmor"></a>

### AppArmor

AppArmor restricts each confined program to the files, network access, and
capabilities listed in its profile, even if the program runs as root.
AppArmor also restricts the use of unprivileged user namespaces. See
[AppArmor](../../how-to/security/apparmor.md#apparmor) and
[AppArmor](https://documentation.ubuntu.com/security/security-features/privilege-restriction/apparmor/).

<a id="security-architecture-yama"></a>

### Yama

Yama allows a process to attach to another process with `ptrace` only if it is
an ancestor of that process, or has the required capability. See
[`ptrace` scope](https://documentation.ubuntu.com/security/security-features/process-memory/#ptrace-scope).

<a id="security-architecture-namespaces"></a>

### Namespaces and cgroups

Namespaces and cgroups limit which resources a process can see, and how much
of them it can use. Containers and snaps build on them. See
 and
[cgroups](https://documentation.ubuntu.com/security/security-features/privilege-restriction/cgroups/).

<a id="security-architecture-policy"></a>

### Security policy

Policies for these mechanisms, such as AppArmor profiles, seccomp filters, and
`nftables` rules, are written and managed in userspace. Once loaded, the kernel
enforces them, and a process cannot bypass them without the privileges to
replace the policy.
