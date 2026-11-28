# Checkmk Configuration Standards

## Purpose

This document defines the sanitized configuration model used to scale Checkmk monitoring consistently across the homelab.

The objective is to avoid per-host configuration where inherited settings, controlled classifications, labels, contacts, and rules can express the same intent more reliably.

See [`checkmk-notifications.md`](checkmk-notifications.md) for the outbound mail-delivery implementation and [`alerting-roadmap.md`](alerting-roadmap.md) for cross-platform alert ownership.

## Design principles

1. Use folders as configuration-inheritance boundaries, not merely visual organization.
2. Keep the folder hierarchy shallow until a real inheritance requirement justifies another level.
3. Use host tags for controlled classifications that will be referenced repeatedly by rules.
4. Use labels for flexible descriptive metadata that does not require a rigid taxonomy.
5. Avoid duplicating information already discovered by Checkmk or represented by another classification mechanism.
6. Prefer rules targeted by reusable classifications over explicit host lists.
7. Review effective parameters after introducing a new rule to verify the intended scope and resulting values.
8. Use stable semantic host identifiers rather than IP addresses as Checkmk host names.
9. Use dedicated least-privilege monitoring credentials for authenticated active checks rather than reusing application service accounts.
10. Tune only the specific parameter responsible for a non-actionable condition rather than suppressing an entire service check.
11. Suppress implementation-level hypervisor services when the corresponding guest condition is already monitored directly.
12. Use contact groups and assignment rules for notification ownership rather than hard-coded recipient addresses in individual notification rules.
13. Validate both rule evaluation and actual notification delivery after changing contact or notification routing.

## Host naming standard

Checkmk host names follow this pattern:

```text
<environment>-<service>[-<role>]-<nn>
```

Examples:

```text
prod-dns-01
prod-files-01
prod-mon-01
prod-hv-01
dev-app-01
```

The optional role segment is used only when a service is split into distinct tiers, for example:

```text
dev-sam-app-01
dev-sam-db-01
```

Naming rules:

* use lowercase characters
* use hyphens as separators
* use short, controlled environment identifiers such as `prod`, `dev`, and `lab`
* identify the stable service or operational purpose rather than the product, operating system, hypervisor, or IP address
* use a two-digit instance suffix beginning with `01`
* keep the Checkmk host name stable when the implementation changes
* store the network address separately in the Checkmk IPv4 or IPv6 address field when monitoring an addressed system
* use the same naming pattern for logical application hosts (for example, `prod-portal-01`); configure the destination separately in the active-check rule
* use the Alias field for a friendly product or workload name when useful

This separates system identity from addressing and implementation details. A logical application host represents an externally reachable service rather than its underlying server or container. Keep the identifier stable across hosting changes and group related endpoint checks on the same logical host.

## Folder model

The initial folder model separates lifecycle environments first, then introduces platform or operational groupings where they provide useful inheritance behavior.

```text
Main
├── Production
│   ├── Linux
│   │   ├── Infrastructure
│   │   └── Monitoring
│   ├── Appliances
│   │   └── Home Automation
│   ├── Network
│   └── External Services
└── Development
    └── Linux
```

Additional folders should be created only when they provide a meaningful configuration or permission boundary.

### External Services folder inheritance

Production / External Services is the inheritance boundary for agentless logical production service hosts. The standard defaults are Production environment, External Service platform, Not Applicable virtualization, No IP address, no Checkmk agent or API integrations, and no SNMP. Assign Service Class, Service Criticality, and role labels according to the workload. Verify effective inherited settings before activation. The logical host must not depend on ping or agent connectivity; availability is evaluated through its active services.

## Custom host tags

Custom host tags are grouped under a common classification topic.

### Environment

| Tag ID | Display value |
|---|---|
| `production` | Production |
| `development` | Development |
| `lab` | Lab |

### Service Criticality

| Tag ID | Display value |
|---|---|
| `critical` | Critical |
| `high` | High |
| `normal` | Normal |
| `low` | Low |

### Platform

| Tag ID | Display value |
|---|---|
| `linux` | Linux |
| `windows` | Windows |
| `appliance` | Appliance |
| `network` | Network |
| `external_service` | External Service |

### Virtualization

| Tag ID | Display value |
|---|---|
| `vm` | VM |
| `container` | Container |
| `physical` | Physical |
| `virt_not_applicable` | Not Applicable |

### Service Class

| Tag ID | Display value |
|---|---|
| `core_infrastructure` | Core Infrastructure |
| `application` | Application |
| `monitoring` | Monitoring |
| `development` | Development |
| `utility` | Utility |

## Labels

Labels provide flexible metadata that complements the controlled host tags.

Current label patterns include:

```text
role:<service-role>
backup:<backup-policy>
hypervisor:<platform>
```

Examples:

```text
role:dns
role:application-development
role:fileshare
role:monitoring
role:hypervisor
backup:daily
hypervisor:proxmox
```

Do not create labels that duplicate existing tag values or Checkmk-discovered metadata.

## Rule targeting standard

Rules should normally target reusable classifications rather than individual hosts.

Validated patterns include:

* development filesystem thresholds targeted through environment, platform, virtualization, and folder scope
* active DNS checks targeted through production, core-infrastructure, and DNS-role classifications
* authenticated SMB checks targeted through production, core-infrastructure, and file-share role metadata
* application web checks targeted through service class and service-role metadata
* external HTTPS checks targeted through external-service classification and application-specific role labels
* Linux-container memory tuning targeted through platform and virtualization tags
* hypervisor service suppression targeted through production, Linux, physical, core-infrastructure, and hypervisor-role metadata
* SMART temperature thresholds targeted through the hypervisor classifications and drive-model sensor identifiers
* contact-group assignment targeted broadly through reusable host scope rather than per-host recipient configuration

### External service rule targeting

Use Production / External Services folder scope, Production environment, External Service platform (`external_service`), Not Applicable virtualization (`virt_not_applicable`), Application service class, and a workload-specific `role:<service-role>` label. For example, `role:customer-portal` is an illustrative role, not a live label. Target active HTTP/HTTPS rules using reusable classifications and the appropriate role rather than explicit host lists. Configure separate Website Availability and Application Health services where a health endpoint exists. Specify destination DNS name, HTTPS, request path, TLS/SNI and expected response as applicable in each rule. Exclude logical hosts from agent-based or ping-dependent rules. Review effective rule matching before activation.

The intended operating model is:

```text
Folder inheritance
      +
Controlled host tags
      +
Flexible labels
      +
Rule conditions
      |
      v
Consistent effective monitoring behavior
```

## Notification routing standard

Notification ownership should be expressed through Checkmk contacts and contact groups rather than hard-coded email addresses in reusable notification rules.

The operating model is:

```text
Monitored object
      |
      v
Contact-group assignment rule
      |
      v
Contact group
      |
      v
Checkmk contact
      |
      v
Notification rule
```

Standards:

* use contact groups to represent operational ownership
* assign contact groups through rules or inherited configuration rather than per-host edits where practical
* store the actual destination email address on the Checkmk contact
* keep notification rules focused on event conditions and delivery methods
* configure a fallback email destination for unmatched notifications
* avoid embedding personal email addresses directly in reusable notification rules
* validate effective contact-group assignment on at least one representative host after introducing or changing a routing rule
* use Checkmk notification prediction to verify rule matching and contact selection
* use an actual notification test to verify plug-in execution and mail delivery after routing changes
* keep SMTP credentials and live recipient addresses outside the public repository

The initial administrative contact group is applied broadly to monitored hosts. More granular groups should be introduced only when operational ownership actually differs.

## Baseline notification rule standard

The initial global HTML email rule provides both problem and recovery coverage.

Host events:

* any state to `DOWN`
* any state to `UP`

Service events:

* any state to `WARN`
* any state to `CRIT`
* any state to `UNKNOWN`
* any state to `OK`

The baseline rule currently has no time-period restriction, notification-count limit, or periodic-notification throttling.

Warning notifications remain enabled during the initial observation period. Future suppression, delays, routing differences, or reminder behavior should be based on observed alert quality rather than configured preemptively.

Changes to the baseline notification rule should be validated in two stages:

1. confirm the rule predicts the intended contact and notification method
2. trigger an actual test notification and verify successful delivery

### External service notification behavior

Website Availability and Application Health are independent service-level availability indicators. A logical host UP state is not evidence that either endpoint is healthy. Apply the baseline service problem and recovery notification policy, subject to effective contact assignment and notification settings. Verify notification prediction and independently test actual problem and recovery delivery without disrupting production. Record the result separately from active-check validation; an OK check does not prove notification delivery.

See [`checkmk-notifications.md`](checkmk-notifications.md) for the mail-transport design and validation path.

## Linux host onboarding standard

The validated Linux onboarding sequence is:

1. choose a host name using the naming standard
2. place the host in the appropriate folder
3. set the explicit network address separately from the host name
4. apply required inherited and explicit classifications
5. install the Checkmk Linux agent package
6. register the agent using the same Checkmk host name
7. restrict the agent listener to the monitoring server where host firewalling is enabled
8. validate agent connectivity
9. run service discovery
10. review discovered host labels and services before acceptance
11. activate the configuration
12. confirm host and accepted service state
13. review effective parameters when new rules or classifications are introduced
14. add application-level active checks for important services where practical
15. verify contact-group assignment before relying on notifications for the host

## External service onboarding standard

1. Identify the application and its public HTTPS entry point and supported health endpoint, if available.
2. Create a stable logical host in Production / External Services using the naming standard.
3. Verify inherited external-service classification, No IP, no agent/API integrations, and no SNMP settings.
4. Assign Application service class (for web applications), appropriate Service Criticality, and a workload-specific role label.
5. Configure role-targeted active HTTPS rules for Website Availability and Application Health as applicable, including destination, path, TLS settings, and expected response criteria.
6. Review effective rule scope and contact-group assignment; ensure unrelated roles and agent-based hosts are excluded.
7. Activate changes and verify that expected services appear and report OK. No production agent installation or new inbound firewall rule is needed when existing public HTTPS endpoints are reachable from the monitoring server.
8. Verify notification prediction and independently test problem and recovery delivery using a controlled test that does not interrupt production. Record notification testing as pending until completed.
9. Record results and exceptions in the relevant maintenance documentation, excluding live hostnames, topology, and secrets from public documentation.

The initial external application onboarding validated Website Availability and Application Health as OK over HTTPS, without additional production agent or firewall configuration. Notification delivery for these services has not yet been independently tested.

## Authenticated active-check credentials

Authenticated service checks should use dedicated monitoring identities wherever practical.

Requirements:

* do not reuse a write-capable application service account when read-only monitoring is sufficient
* use non-login operating-system identities where the monitored protocol supports separate service credentials
* grant only the minimum protocol and resource permissions required by the active check
* validate the credential manually before placing it into Checkmk
* verify denied operations as well as allowed operations when enforcing least privilege
* never commit monitoring passwords or automation secrets to the public repository

For SMB monitoring, the validated pattern uses a dedicated Samba account that can authenticate and enumerate a monitored share but cannot create or modify content.

## Linux container memory thresholds

Small Linux containers can show elevated page-table usage as a percentage of their limited assigned RAM even when ordinary memory availability is healthy.

The effective parameters of the Linux memory service should be inspected before changing thresholds. In the current container baseline, the non-actionable warning was isolated specifically to the page-table percentage component.

A dedicated rule therefore changes only the page-table thresholds for hosts matching:

```text
Platform = Linux
Virtualization = Container
```

Current page-table levels:

* warning: 15 percent
* critical: 25 percent

All other Linux memory parameters remain at their normal defaults. This preserves RAM, swap, committed-memory, and other memory alerts while reducing known container-specific noise.

## Hypervisor monitoring standards

Physical hypervisors require additional filtering so host monitoring does not become a duplicate inventory of guest implementation details.

The current hypervisor scope is:

```text
Environment = Production
Platform = Linux
Virtualization = Physical
Service Class = Core Infrastructure
Host label = role:hypervisor
```

### Interface ownership

Monitor only host-level interfaces that represent actual infrastructure, such as the physical NIC and intentional Proxmox bridge.

Guest firewall bridges, firewall link interfaces, TAP interfaces, virtual Ethernet interfaces, and similar guest plumbing are disabled at the hypervisor layer. Guest networking state is owned by guest monitoring where applicable.

### Filesystem ownership

Monitor the host filesystem, ZFS pool, backup datasets, and other major host-managed datasets.

Per-guest ZFS subvolume filesystems are disabled at the hypervisor layer because capacity and service state for those workloads are monitored through their guest objects.

### SMART monitoring

Use the current `smart_posix` agent plug-in for physical disk health.

SMART services should include drive-health statistics and temperature where supported. Temperature thresholds should be tuned only when generic defaults are inappropriate for the installed drive class or model. The effective check item should be verified before building Sensor ID conditions because the visible service name can differ from the internal item used by the ruleset.

Temperature rules are scoped by drive model rather than by full service name or serial number so replacement drives of the same class inherit the intended policy without exposing device-specific identifiers.

Current validated levels are:

| Drive class | Warning | Critical |
|---|---:|---:|
| High-capacity NAS HDD | 55 degrees Celsius | 60 degrees Celsius |
| SATA SSD | 55 degrees Celsius | 65 degrees Celsius |

The HDD warning threshold was raised after observation showed normal thermal cycling repeatedly crossing the earlier threshold without evidence of drive-health degradation. The SSD received its own rule because the generic SMART temperature levels were materially below its expected operating range.

Threshold changes should be based on the drive manufacturer's operating guidance and observed steady-state behavior. Do not globally weaken SMART temperature monitoring to solve noise from one model.

### Proxmox API integration

The Proxmox special agent should use a dedicated read-only Proxmox identity with auditor-level permissions.

If the integration itself crashes after network, TLS, authentication, and permission paths have been validated, disable only the special-agent rule rather than removing the healthy Linux-agent monitoring path. Treat the integration as a deferred enhancement until compatibility is restored.

## Container considerations

Linux containers may require additional runtime capabilities for modern systemd services used by monitoring agents. When a service fails with a namespace-related systemd status, prefer correcting the container capability model rather than disabling service hardening.

For the current unprivileged Proxmox LXC model, enabling the required nesting capability resolved namespace failures affecting the Checkmk agent controller and other systemd services.

Container network configuration should also be kept intentional. Unused DHCPv6 configuration can delay network readiness and dependent service startup, so unused address-family configuration should be removed rather than left to time out during boot.

A privileged file-services container exposed a separate expected limitation: the guest AppArmor loader could not replace kernel profiles while the container remained confined by the Proxmox host. The guest AppArmor loader was disabled after confirming that host-level confinement remained in place, preventing a non-actionable failed-unit alert without weakening the container boundary.

## Publication requirements

Public examples must not expose:

* private IP addresses
* live internal or public hostnames
* site secrets or registration credentials
* authentication material
* notification destinations
* SMTP credentials
* password-manager contents
* SNMP credentials
* API tokens

The public documentation should preserve architecture, taxonomy, workflow, notification ownership, and operating decisions while omitting live topology and secrets.
