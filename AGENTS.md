# Harnes device installer
- Public macOS/Linux bootstrap for the separate private harnes-remote project. Source entry `install.sh` (POSIX shell); it installs pinned agent/runtime releases, not application code.
- Static validation: `sh -n install.sh`; test platform branches in isolated disposable homes with reviewed fixtures. Do not run the actual installer on live devices or publish releases during validation.
- Preserve archive checksum validation, pairing/explicit local authorization, current-user installation and existing device identities. Do not expand workspace permissions or embed provider credentials.
- README documents pairing and local setup. Read relevant sections only. Release artifacts and versions must be verified against their actual upstream source before changing pins.
