## WSL2 Kernel Parameter Limitations

Attempts to enforce the following sysctl parameters were made:

- `kernel.dmesg_restrict`
- `kernel.kptr_restrict`

On WSL2, these parameters reverted to default values after reload,
indicating enforcement is constrained by the Microsoft-managed kernel.

This limitation was documented and accepted as an environmental boundary.
