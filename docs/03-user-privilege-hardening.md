## Objective
Reduce risk from credential misuse by enforcing least privilege and
tightening authentication controls.

## Baseline Observation
Enumerated local users using:
```bash
cut -d: -f1 /etc/passwd
## Sudo Configuration Review

### Objective
Ensure administrative privilege escalation is tightly controlled
and protected against common misconfigurations.

### Review Method
The sudoers configuration was reviewed using:
```bash
sudo visudo

