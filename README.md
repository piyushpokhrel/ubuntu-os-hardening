# 01 – Environment Setup & Baseline Identification

## Objective
Establish a known, clean baseline for the Ubuntu system prior to applying
any hardening or security controls.

## System Environment
- Distribution: Ubuntu 24.04.3 LTS
- Codename: noble
- Kernel: 6.6.87.2-microsoft-standard-WSL2
- Platform: Windows Subsystem for Linux (WSL2)

## Notes on WSL Context
This system runs under WSL2, which uses a Microsoft-managed Linux kernel.
As a result:
- Direct firmware and BIOS access is not available
- Kernel modification is out of scope
- The project focuses on OS-level hardening and integrity monitoring

## Baseline Assumption
The system is assumed to be in a clean, uncompromised state at initialization.
All changes after this point are intentional and documented.

## Verification Commands
```bash
lsb_release -a
uname -r
# Ubuntu OS Hardening & Integrity Monitoring

## Overview
This project documents a defensive security hardening process applied to
an Ubuntu Linux system. The focus is on reducing attack surface, enforcing
least privilege, and detecting unauthorized changes to system and boot-
critical components.

## Scope
- OS-level hardening
- Service minimization
- User and privilege control
- File integrity monitoring
- Boot component visibility
- Logging and auditing

## Out of Scope
- Firmware modification
- Secure Boot key management
- Active exploitation
- Malware execution on host systems

## Environment
- OS: Ubuntu 24.04.3 LTS
- Kernel: 6.6.87.2-microsoft-standard-WSL2
- Platform: WSL2 on Windows

## Threat Model (High-Level)
The project assumes:
- An attacker may gain user-level access
- Persistence may be attempted via startup mechanisms
- The defender’s goal is detection, containment, and visibility

## Repository Structure
- docs/     → Detailed hardening steps and rationale
- scripts/  → Supporting scripts for integrity and auditing
- logs/     → Sample outputs and evidence
- diagrams/ → Architecture and boot-chain visuals

## Disclaimer
This project is intended for educational and defensive security research only.
