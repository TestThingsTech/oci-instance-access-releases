# OCI Instance Access

OCI Instance Access is a cross-platform desktop utility for quickly opening and managing the graphical console of Oracle Cloud Infrastructure compute instances.

The application runs locally and uses an existing OCI CLI profile with session-token authentication. It discovers instances across accessible compartments and subscribed regions, creates temporary OCI console connections, and displays the graphical VNC console securely in a local browser.

## What it can do

- Browse instances by region and compartment.
- Search subscribed regions using a full instance OCID or partial display name.
- Find OCI Secure Desktop instances assigned to a user.
- Open graphical instance consoles through the integrated browser VNC viewer.
- Start, stop, or force-reboot selected instances without an active console.
- Display live state for instances in the connection list.
- View and manage boot and block-volume attachments with state-aware safeguards.
- Refresh session tokens, switch OCI users and profiles, and identify missing OCI permissions.
- Automatically update through signed release manifests and SHA-256-verified downloads.

## Download and install

No GitHub account is required. Open [Releases](https://github.com/TestThingsTech/oci-instance-access-releases/releases) and download only the entry point for your operating system.

### Windows

Download and run `OCI-Instance-Access-Launcher.exe`. The launcher is the complete click-to-run entry point; it securely installs or updates the application in the current user's application-data directory and then starts it. A traditional Windows installation is not required.

### macOS

Download `Install-OCI-Instance-Access-macOS.command`. Homebrew is required when Python 3.11 or newer is not already installed. If `brew --version` does not work, install and configure Homebrew first:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
if [ -x /opt/homebrew/bin/brew ]; then
  echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> "$HOME/.zprofile"
  eval "$(/opt/homebrew/bin/brew shellenv)"
else
  echo 'eval "$(/usr/local/bin/brew shellenv)"' >> "$HOME/.zprofile"
  eval "$(/usr/local/bin/brew shellenv)"
fi
```

Then install OCI Instance Access:

```bash
curl -fL -o Install-OCI-Instance-Access-macOS.command "https://github.com/TestThingsTech/oci-instance-access-releases/releases/latest/download/Install-OCI-Instance-Access-macOS.command"
chmod +x Install-OCI-Instance-Access-macOS.command
./Install-OCI-Instance-Access-macOS.command
```

The remaining release assets—including the Windows application archive, Python wheel, and JSON/signature files—are verified installation and automatic-update payloads. Users do not launch those files directly.

## Requirements

- An OCI account and authenticated OCI CLI profile.
- Permission to read the desired compartments and instances.
- Additional OCI permissions for console connections, power operations, or volume management.
- A supported web browser.

The application checks available permissions after authentication and identifies common missing access needed by its features.

## Security and privacy

OCI Instance Access runs on the local computer and binds its web interface to `127.0.0.1`. OCI credentials, session tokens, instance information, and console traffic are not sent to a third-party application service.

The launchers and macOS installer accept only manifests signed by the application's embedded Ed25519 public key. Downloads are restricted to approved GitHub HTTPS hosts and verified with SHA-256 before installation. Archive paths and links are validated before extraction, and the last verified installed version remains available if an update cannot be verified.

OCI configuration, session tokens, signing keys, source code, logs, and local runtime data are not published in this binary-release repository.

## Disclaimer

This project is an independent community tool published by **TestThingsTech**. It is **not** an Oracle product, and it is not affiliated with, endorsed by, or supported by Oracle. It is provided as-is without warranty.

The same disclaimer applies to other tools published by **TestThingsTech**. Validate this tool in your own environment before production use.
