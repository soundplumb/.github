# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| `0.1.x` | Yes |

## Security Model

| Property | Guarantee |
| --- | --- |
| Offline scanning | Opens zero outbound network sockets during scans and never uploads Unity scenes, C# scripts, FMOD metadata, or compiled `.bank` files. |
| Read-only access | `soundplumb scan` never modifies project files and writes only to the report path you specify. |
| Offline license checks | Paid certificates verify locally using the Ed25519 public key embedded in the binary. Activation limits are checked in `/license.html` at mint time rather than by hardware fingerprinting on your workstation. |
| Signed installers and checksums | Release archives ship with `SHA256SUMS.txt`. macOS binaries are ad-hoc signed, not Apple notarized (`install.sh` clears quarantine automatically; for Homebrew, run `xattr -d com.apple.quarantine "$(which soundplumb)"` if Gatekeeper prompts). Early `v0.1.0` Windows executables are unsigned and submitted to Microsoft Security Intelligence (WDSI ID `4be32d80-1964-4484-a583-9f22691ef864`). |

## Reporting a Vulnerability

Send security reports privately to `hello@mellowdata.net` with steps to reproduce, your operating system, and the output of `soundplumb --version`. Do not open public issues with unreleased game assets or vulnerability exploits.
