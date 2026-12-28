# Proxmox VE Hypervisor Maintenance Runbook

## Purpose

This runbook documents a sanitized maintenance workflow for a standalone Proxmox VE hypervisor hosting Linux containers and virtual machines.

The workflow covers repository validation, DNS validation, package maintenance, kernel updates, guest startup behavior, storage validation, monitoring suppression, and post-reboot recovery.

Environment-specific hostnames, addresses, credentials, and secrets are intentionally omitted.

## Maintenance principles

1. Schedule Checkmk downtime before any disruptive action.
2. Reconcile the live guest inventory before maintenance.
3. Confirm storage health before package or reboot activity.
4. Validate package repositories before upgrading.
5. Review upgrade transactions before accepting removals or dependency changes.
6. Reboot when a new Proxmox kernel is installed.
7. Validate storage, systemd health, networking, DNS, and guest recovery after reboot.
8. Verify guest autostart behavior rather than assuming all workloads will return automatically.
9. Validate unexpected firmware or EFI warnings before treating maintenance as complete.
10. Remove monitoring downtime only after the environment has returned to its expected state.

## Out-of-cycle security maintenance

Hypervisor security patching may be performed independently of the routine guest maintenance cycle when the severity, applicability, or exposure of a newly disclosed vulnerability warrants an earlier change window.

1. Review the official [Proxmox VE security advisories](https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/) and any relevant distribution security notices.
2. Identify the affected host packages, installed versions, minimum fixed versions, prerequisites, and activation requirements. Verify applicability rather than assuming every advisory affects the environment.
3. Confirm the supported repositories offer package versions that satisfy the remediation requirements. A package update may include dependencies or other pending host security updates; review the complete transaction.
4. Define the change scope and expected interruption. Guest operating-system and application updates may remain deferred unless independently required by the advisory.
5. Review current guest backup results, the host recovery plan, and management access outside the affected services before initiating disruptive actions.
6. Validate installed and active versions against the applicable advisories after the update, including any required host reboot or guest shutdown and startup cycle.

Retain advisory identifiers, exact package versions, validation evidence, and any remaining exposure in the private change record. Public documentation should describe the maintenance pattern without publishing live software fingerprints or security findings.

## Pre-maintenance monitoring suppression

Follow the [Checkmk maintenance downtime standard](../../monitoring/checkmk/maintenance-downtime.md).

For hypervisor maintenance that will reboot the host, schedule downtime for:

* the Proxmox hypervisor host object
* every monitored guest expected to become unavailable
* any separately monitored dependent service that will intentionally become unavailable

Use a fixed downtime long enough to include package installation, reboot, guest startup, application validation, troubleshooting, and rollback buffer.

## Pre-maintenance checks

### Reconcile guest inventory

List virtual machines and containers:

```bash
qm list
pct list
```

Record which guests are:

* running and expected to return after reboot
* intentionally stopped
* intentionally excluded from the maintenance window

For a planned host reboot, verify autostart and dependency order for the intended guests before applying the upgrade:

```bash
qm config <vmid> | grep -E '^(onboot|startup):'
pct config <ctid> | grep -E '^(onboot|startup):'
```

Confirm an independent management or console path is available if services hosted on the hypervisor, including any remote-access or DNS workloads, become unavailable.

### Check Proxmox version and kernel

```bash
pveversion -v
uname -r
```

For a specific security advisory, compare the installed and candidate versions of each affected package:

```bash
apt-cache policy <affected-package>
```

Refresh package metadata before relying on the candidate version for a remediation decision.

### Check Debian release

```bash
cat /etc/os-release
```

The configured Debian suite and Proxmox repository suite must match the supported release combination for the installed Proxmox major version.

### Validate repositories

```bash
apt update
```

Investigate repository warnings before applying upgrades.

Review repository definitions when needed:

```bash
cat /etc/apt/sources.list
cat /etc/apt/sources.list.d/*.list 2>/dev/null
cat /etc/apt/sources.list.d/*.sources 2>/dev/null
```

Do not proceed when the Proxmox repository is disabled, points at an incorrect Debian suite, or repeatedly fails to refresh.

### Validate DNS

If repository access reports name-resolution errors, identify the active resolver:

```bash
cat /etc/resolv.conf
```

Test both normal host resolution and the configured DNS server directly.

Examples:

```bash
getent hosts download.proxmox.com
nslookup download.proxmox.com <dns-server>
```

A resolver that is reachable as a gateway but does not answer DNS queries should not be retained as the host's sole nameserver.

### Check storage

```bash
df -h / /boot
pvesm status
zpool status
```

Confirm sufficient root and boot filesystem space for the upgrade. Expected Proxmox storage should report `active`, and ZFS pools should report healthy state before maintenance begins.

### Review snapshot space and backup boundaries

When pool allocation is unexpectedly high, distinguish live dataset consumption from space retained by snapshots before deleting anything.

```bash
zpool list
zfs list -o name,used,usedbysnapshots,usedbydataset,available
zfs list -t snapshot
```

Review scheduled guest backup task results and the backup archive inventory separately from filesystem snapshots. Where an automated filesystem snapshot policy also captures a backup archive dataset, assess whether the additional snapshots provide a required recovery capability or merely retain expired archive data.

Before changing snapshot policy or removing snapshots:

* identify the exact dataset and the snapshot automation responsible
* verify the intended backup archives exist and review retention requirements
* check snapshot holds, clones, replication dependencies and other recovery requirements
* review a destruction dry run for the explicitly selected snapshots
* disable automatic snapshot creation for the specific dataset only when the policy change is appropriate
* compare the backup archive inventory before and after cleanup, and recheck pool health and allocation

Do not apply a blanket snapshot deletion or retention reduction to other datasets. Externally mounted data may fall outside guest backup scope. See the [backup and recovery model](../../backup-recovery/README.md).

After a ZFS software upgrade, distinguish an available pool feature upgrade from an actual storage fault. Pool feature activation is a separate compatibility decision and is not required solely to complete routine package maintenance. Retain compatibility with the intended recovery environment unless the feature upgrade has been separately evaluated.

### Validate UPS monitoring

Where Network UPS Tools (NUT) provides power monitoring, verify the local monitoring client can reach the configured UPS data server and authenticate with the intended monitoring account.

Review service state, recent authentication logs, and UPS telemetry, including line power status, battery charge, load and estimated runtime. If local monitoring fails while network clients remain functional, check the configured listener addresses and the local monitor identity before changing network exposure. Prefer a dedicated monitoring identity and preserve existing authorized clients.

Repeat the checks after reboot. Successful telemetry and authentication do not prove automated shutdown behavior; verify that separately through a controlled exercise.

### Check systemd health

```bash
systemctl --failed
```

Investigate failed units before introducing additional change.

### Review held packages

```bash
apt-mark showhold
```

Unexpected held packages should be understood before upgrading.

## Package maintenance

Refresh metadata:

```bash
apt update
```

Review pending changes and simulate the full upgrade without installing packages:

```bash
apt list --upgradable
apt -s dist-upgrade
```

Review the proposed transaction:

* packages to upgrade
* newly installed packages
* packages to remove
* packages held back

Unexpected removal of core Proxmox packages such as `proxmox-ve`, `pve-manager`, `qemu-server`, `pve-container`, or required storage components is a stop condition.

Resolve unexpected removals, held packages, dependency issues, or missing security fixes before proceeding.

Apply the reviewed full upgrade:

```bash
apt full-upgrade
```

Confirm the live transaction summary is consistent with the simulation before accepting.

Package-news and service-restart prompts may appear during the upgrade. Review them carefully before continuing.

On a Proxmox host, restarting PVE, LXC, networking, or related platform services can temporarily interrupt the web interface, DNS-dependent access paths, and guest availability even before the planned host reboot. Treat a `needrestart` service-selection prompt as a potentially disruptive maintenance action rather than a routine confirmation.

Before accepting broad service restarts:

* confirm Checkmk downtime is already active
* retain a direct management path that does not depend on local DNS or the reverse proxy
* expect browser and SSH sessions to drop temporarily
* do not infer that the host rebooted solely because management access was interrupted

After the package transaction, verify package configuration integrity:

```bash
dpkg --audit
```

No output is expected. Investigate incomplete or improperly configured packages before rebooting.

Confirm whether a reboot actually occurred:

```bash
uptime -s
uname -r
```

If the uptime predates the maintenance window and the running kernel is still the previous version, the host has not rebooted and the planned controlled reboot is still required.

## Pre-reboot validation

After the package transaction finishes:

```bash
pveversion -v
uname -r
pvesm status
systemctl --failed
```

Verify that the installed package versions match the reviewed transaction and applicable security advisories. For packages not shown in the Proxmox version report, use `apt-cache policy <affected-package>` to verify the installed version.

If a new kernel was installed, the running kernel will remain unchanged until reboot. Updated QEMU or LXC runtime binaries may also require a full guest shutdown and startup to replace the running host-side processes. Rebooting only the operating system inside a guest is not sufficient to replace a running QEMU process. A controlled hypervisor reboot can activate the new kernel and recreate guest runtime processes without performing guest operating-system or application upgrades.

Do not reboot if package configuration is incomplete, storage is unexpectedly inactive, or failed systemd units indicate an unresolved platform problem.

## Reboot

Reboot the hypervisor:

```bash
reboot
```

Allow sufficient time for the host, storage, networking, containers, and VMs to initialize.

## Post-reboot validation

After the host returns:

```bash
uname -r
uptime
pveversion -v
pvesm status
systemctl --failed
cat /etc/resolv.conf
```

Confirm:

* the expected new kernel is running
* Proxmox reports the expected package versions and applicable advisory fixes
* any required service restart or guest shutdown and startup has occurred
* all configured storage is active
* no failed systemd units remain
* DNS configuration survived the reboot

For ZFS-backed environments:

```bash
zpool status
```

Confirm pool health before declaring the host recovered.

## Guest recovery

Review all guests:

```bash
qm list
pct list
```

Do not assume a stopped VM represents a boot failure. Check its autostart configuration:

```bash
qm config <vmid> | grep -E '^onboot|^startup'
```

For guests that should start with the hypervisor, configure:

```bash
qm set <vmid> --onboot 1
```

Use Proxmox startup ordering and delay settings when dependency sequencing is required.

Start any expected guest that remains stopped:

```bash
qm start <vmid>
pct start <ctid>
```

Then verify all intended workloads are running.

## UEFI certificate maintenance

Recent Proxmox releases may warn that an OVMF EFI disk has not enrolled the updated Microsoft 2023 UEFI certificates.

Identify the guest operating system and EFI configuration first:

```bash
qm config <vmid> | grep -E '^(name|ostype|bios|machine|efidisk|tpmstate):'
```

When the EFI disk is configured for the updated certificate set and the guest can be safely stopped, enroll the keys while the VM is shut down:

```bash
qm shutdown <vmid>
qm status <vmid>
qm enroll-efi-keys <vmid>
qm start <vmid>
```

For Windows guests using BitLocker, follow the Proxmox warning guidance and suspend or disable BitLocker protection as appropriate before changing EFI keys. Linux guests do not require the BitLocker step.

Confirm the guest boots normally afterward.

## Application validation

Hypervisor recovery is not complete merely because guests show `running`.

Validate each guest through its service-specific runbook. Examples include:

* DNS resolution succeeds
* password-manager web access and client synchronization succeed
* file shares are reachable
* monitoring applications and targets are healthy
* development databases accept queries
* Home Assistant integrations and dashboards remain operational

## Checkmk validation

Before removing scheduled downtime:

1. confirm the Checkmk server is reachable
2. allow hosts and services to refresh
3. confirm the hypervisor returns to its expected monitoring state
4. confirm all maintained guests return to their expected monitoring state
5. investigate any new WARN, CRIT, UNKNOWN, or DOWN state that remains after the maintenance window
6. remove the downtime early only after validation, or allow the fixed downtime to expire

## Rollback

Rollback depends on the failure domain.

### Repository or DNS configuration

Restore the prior known-good repository or resolver configuration only when it is compatible with the currently installed Proxmox and Debian release.

### Package regression

Use known-good package versions or restore the hypervisor from the established recovery method. Avoid mixing package sets from unsupported Debian or Proxmox release combinations.

### Guest startup configuration

Autostart can be disabled when needed:

```bash
qm set <vmid> --onboot 0
```

### EFI enrollment

If EFI changes prevent a guest from booting, restore the guest from a known-good backup or VM-level recovery point.

## Completion criteria

Hypervisor maintenance is complete only when:

* repository configuration is valid
* package maintenance succeeds with no unresolved package configuration issues
* applicable security fixes are installed and required activation steps are complete
* the expected kernel is running
* storage is active and healthy
* no unexplained failed systemd units remain
* DNS resolution works and persists
* all intended guests are running
* guest autostart configuration matches policy
* application-level validation succeeds
* affected Checkmk hosts return to expected monitored states
* scheduled downtime is removed or allowed to expire after validation
* material changes and deviations are recorded
