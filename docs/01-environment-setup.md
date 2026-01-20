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
