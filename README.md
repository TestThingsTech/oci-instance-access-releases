# OCI Instance Access

OCI Instance Access is a local desktop utility for finding Oracle Cloud
Infrastructure compute instances and opening the access method you need. It
uses an OCI CLI profile already authenticated on your computer and displays its
interface in your local browser. No OCI credentials or instance data are sent
to a third-party application service.

## What it does

- Finds instances by compartment, partial display name, full OCID, or assigned
  OCI Secure Desktop user.
- Opens VNC console and serial-terminal sessions through temporary OCI console
  connections.
- Opens SSH directly or through a compatible OCI Bastion, including
  port-forwarding fallback when Managed SSH is unavailable.
- Opens RDP through the operating system's client, directly or through an OCI
  Bastion port-forwarding session.
- Keeps multiple instance sessions available while you move between them.
- Supports SSH file transfer, VNC screen capture, power actions, and boot or
  block-volume attachment management.
- Shows access requirements and useful permission errors for the selected OCI
  profile.
- Installs updates only after verifying signed manifests and SHA-256 hashes.

## Install

Open the [Releases page](https://github.com/TestThingsTech/oci-instance-access-releases/releases)
and use only the entry point for your operating system. The other assets are
signed installation and automatic-update payloads.

### Windows

Download and run **`OCI-Instance-Access-Launcher.exe`**. It installs or updates
OCI Instance Access for the current user and then opens the application. A
traditional Windows installation is not required.

### macOS

Open Terminal and run this complete block:

```bash
cd "$HOME/Downloads"
curl -fL -o Install-OCI-Instance-Access-macOS.command \
  "https://github.com/TestThingsTech/oci-instance-access-releases/releases/latest/download/Install-OCI-Instance-Access-macOS.command"
chmod +x Install-OCI-Instance-Access-macOS.command
./Install-OCI-Instance-Access-macOS.command
```

The installer reuses Python 3.11 or newer when it is already available. If
Python is missing, it detects an existing Homebrew installation. If needed, it
asks separately before installing Homebrew and before installing Python 3.12,
then verifies Python before downloading Instance Access. It does not reinstall
an existing Homebrew or Python installation.

After installation, open **OCI Instance Access** from `~/Applications`. If it
does not start, review:

```bash
tail -n 100 "$HOME/Library/Logs/OCI Instance Access/install.log"
tail -n 100 "$HOME/Library/Logs/OCI Instance Access/launcher.log"
```

#### Uninstall from macOS

Quit OCI Instance Access, then run:

```bash
rm -rf "$HOME/Applications/OCI Instance Access.app"
rm -rf "$HOME/Library/Application Support/OCI Instance Access"
rm -rf "$HOME/Library/Logs/OCI Instance Access"
```

This removes the generated app, its private Python runtime, downloaded
Instance Access files, and its logs. It does **not** remove Homebrew, Python,
the OCI CLI, OCI profiles under `~/.oci`, SSH keys, or other user data.

## Requirements

- An OCI account and an authenticated OCI CLI profile.
- Permission to inspect the desired compartments and instances.
- Feature-specific OCI permissions for console connections, Bastion sessions,
  power operations, Secure Desktop discovery, or volume management.
- A supported browser.
- For RDP, an operating-system RDP client. On macOS, install Windows App or
  Microsoft Remote Desktop from the Mac App Store.

The application checks available access after authentication and identifies
common permissions required by each feature.

## Security and privacy

The application binds its web interface to `127.0.0.1`. OCI configuration and
session tokens remain in their normal local OCI locations. Temporary console
and Bastion keys are kept in process memory, and temporary OCI sessions are
removed when their corresponding connections close.

The Windows launcher and macOS installer accept only manifests signed by the
embedded Ed25519 public key. Downloads are restricted to approved GitHub HTTPS
hosts and verified with SHA-256 before installation. The last verified version
remains available when an update cannot be verified.

## Disclaimer

This project is an independent community tool published by
**TestThingsTech**. It is **not** an Oracle product, and it is not affiliated
with, endorsed by, or supported by Oracle. It is provided as-is without
warranty.

The same disclaimer applies to other tools published by **TestThingsTech**.
Validate this tool in your own environment before production use.
