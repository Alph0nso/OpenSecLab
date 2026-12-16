# Project Scripts

Store small, reusable scripts for creating or inspecting the lab. Scripts should make their effects clear, accept parameters rather than hiding machine-specific values, and avoid secrets. Explain prerequisites, how to run, expected output, and how to undo changes.

Prefer read-only inspection helpers first. Any script that creates, changes, or deletes VirtualBox VMs or networks must state exactly what it changes and be reviewed before use. Do not run destructive cleanup automatically.

Current status: no project scripts have been added. Lab commands are being taught interactively first; we will automate only stable, repeated steps.
