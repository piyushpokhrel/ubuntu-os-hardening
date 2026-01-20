
# 02 – Attack Surface Reduction

## Objective
Reduce the system’s attack surface by identifying and disabling
unnecessary services enabled by default.

## Baseline Observation
The following command was used to enumerate enabled services:

```bash
systemctl list-unit-files --type=service --state=enabled

## Service Evaluation & Actions

Each enabled service was reviewed using the following criteria:
- Is the service required for system operation?
- Does it expose network interfaces?
- Does it increase attack surface without clear benefit?
- Is it required in a WSL2 context?

### Service Review Table

| Service Name | Default State | Action | Rationale |
|-------------|---------------|--------|-----------|
|              | Enabled       |        |           |
| cups.service | Not present | No action | Only libcups library is installed; no printing daemon or service is active |
| apport.service | Enabled | Disabled | Crash reporting is not required for this WSL2 hardening lab; reduces background components |
| wsl-pro.service | Enabled | Disabled | Background bridge to Ubuntu Pro agent on Windows; not required for lab and was retry-looping |
| ubuntu-advantage.service | Enabled | Disabled | Ubuntu Pro subscription management not required for standalone WSL2 hardening lab |
| ua-reboot-cmds.service | Enabled | Disabled | Ubuntu Pro oneshot reboot helper; runs only when Pro is attached and marker files exist (not applicable in this WSL2 lab) |


### note on apport.service disable verification
- Verified `apport.service` is disabled using `systemctl is-enabled apport`


### Library vs Service Distinction

The presence of `libcups2` indicates that printing-related libraries
are installed for application compatibility. However, no `cups.service`
unit exists, and no printing daemon is running. Libraries alone do not
introduce network exposure or active attack surface.
### Observation (WSL2)
`wsl-pro.service` attempted to connect to a Windows-side agent and repeatedly retried when unavailable.
This background retry behavior was considered unnecessary for this hardening lab and removed.
### WSL2-Specific Observation

The `wsl-pro.service` attempted repeated connections to a Windows-side
Ubuntu Pro agent and entered a retry loop when unavailable. This behavior
introduced unnecessary background activity and was removed as part of
attack surface reduction.
##ubuntu advantage

Ubuntu Pro services are designed for enterprise subscription management
and fleet-level security updates, which are outside the scope of this project.


### Conditional / One-shot Pro Services

`ua-reboot-cmds.service` is a `Type=oneshot` unit that only executes when
Ubuntu Pro is attached and specific marker files exist. In this WSL2 lab,
those trigger conditions are not met, and the service remains disabled to
simplify the system profile and remove unused Pro-related functionality.
