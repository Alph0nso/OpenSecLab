# Validation Records and Evidence

This folder records what was actually tested. A design statement or a VM that powers on is not proof that traffic policy works.

## Status meanings

- **Planned:** test is written down but not run.
- **Pass:** observed behavior matches the expected result, with evidence recorded.
- **Fail:** observed behavior does not match; record symptoms and troubleshooting.
- **Blocked:** test could not be run; record the dependency or resource limit.

For each test, capture date, project/lab revision, VM and software versions, source, destination, protocol/service, expected behavior, observed behavior, result, and sanitized evidence path. Include both permitted and denied examples. Never publish credentials, personal data, or unredacted host configuration.

<<<<<<< HEAD
Use the [validation record template](templates/validation-record.md). Current status: switch software readiness is verified on CORE-DIST and ACCESS-USER in [ovs-switch-readiness-2026-12-16.md](ovs-switch-readiness-2026-12-16.md); no end-to-end Stage 1 network tests have passed yet. Temporary loopback-only SSH access to CORE-DIST is validated in [ssh-host-forward-2026-12-16.md](ssh-host-forward-2026-12-16.md).
=======
Use the [validation record template](templates/validation-record.md). Current status: the network design and Stage 1 network tests are planned; no enterprise network tests have passed yet. Temporary loopback-only SSH access to `OSL-CORE-DIST` is validated in [ssh-host-forward-2026-12-16.md](ssh-host-forward-2026-12-16.md).
>>>>>>> 6c660865e55a9a0d38328da9d029a81db12ac4c4
