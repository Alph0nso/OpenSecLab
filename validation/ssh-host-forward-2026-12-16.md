# Validation Record: SSH over VirtualBox NAT

- **Date/time:** 2026-12-16 (time not recorded)
- **Lab/stage:** Stage 1 setup, `OSL-CORE-DIST`
- **Status:** Pass
- **Design or config revision:** Initial VM setup; NAT port forwarding intended but not yet confirmed
- **VirtualBox version:** 7.2.22
- **VMs and guest versions:** `OSL-CORE-DIST`, Ubuntu Server 26.04.1

## Test setup

- **Source:** Windows 11 host
- **Destination:** `127.0.0.1:2222` forwarded to the VM's SSH port `22`
- **Protocol/service:** TCP / SSH
- **Command or procedure:** PowerShell `Test-NetConnection 127.0.0.1 -Port 2222`

## Expected result

After OpenSSH Server is running in Ubuntu and VirtualBox Adapter 1 has a TCP NAT rule from host `127.0.0.1:2222` to guest port `22`, `TcpTestSucceeded` should be `True`.

## Observed result

Initial `Test-NetConnection` returned `TcpTestSucceeded: False` because the NAT forward was absent. After the rule was added, SSH reached the VM but initially stopped on a changed host identity. The ED25519 fingerprint `SHA256:uenNhvcI9vBfeNYX079sSK+AMesGM4K27K3KwSiRF4o` was verified against the VM's private host key. The stale Windows `known_hosts` entry was removed, and the user confirmed successful SSH login as `coredist`.

## Evidence

- **Evidence path(s):** Initial PowerShell result and final SSH login confirmation transcribed from the user's project conversation; no separate file or screenshot supplied.
- **Sanitization performed:** No credentials or private host addresses were included.

## Troubleshooting and learning notes

- **What failed or surprised you:** The initial TCP check failed because the NAT forward was absent. After the forward was configured, SSH stopped at a host-key mismatch warning.
- **Cause:** Missing NAT port-forward rule caused the first failure. A stale saved host key caused the warning; fingerprint comparison confirmed the new key belonged to this VM.
- **Fix or next action:** The loopback-only NAT forward is configured, the verified stale host entry was removed, and SSH login as `coredist` succeeded. Directly saving the VM's configuration from the assistant environment was denied because the VM file is under `D:\vms`, outside the writable project workspace.
- **Concept learned:** VirtualBox NAT blocks inbound connections without a port-forward rule. SSH host-key checking protects against connecting to a different or unexpected server and should be cleared only after verifying the new fingerprint.
