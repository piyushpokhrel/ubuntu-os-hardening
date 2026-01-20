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
## Password Policy Enforcement

### Objective
Strengthen authentication by enforcing minimum password complexity
and reuse resistance at the PAM level.

### Configuration
Password quality controls were explicitly defined in:
`/etc/security/pwquality.conf`

### Enforced Parameters
- Minimum length: 12 characters
- Minimum character classes: 4
- Required difference from previous password: 4 characters
- Maximum repeated characters: 3
- Limited retry attempts during password changes

### Verification
Weak password attempts were rejected during testing, confirming
that `pam_pwquality` enforcement is active.

