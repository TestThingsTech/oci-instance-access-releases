# OCI Instance Access releases

This public repository contains signed, binary-only releases of OCI Instance
Access. Application source is maintained separately in a private repository.

No GitHub account is required to download a release.

## Download

Open **Releases** and download only the entry point for your operating system:

- Windows: `OCI-Instance-Access-Launcher-vX.Y.Z.exe`
- macOS: `Install-OCI-Instance-Access-macOS.command`
- Linux, when included: the versioned launcher archive matching the computer's
  `x86_64` or `aarch64` architecture

On macOS, install from Terminal:

```sh
curl -fL -o Install-OCI-Instance-Access-macOS.command "https://github.com/TestThingsTech/oci-instance-access-releases/releases/latest/download/Install-OCI-Instance-Access-macOS.command"
chmod +x Install-OCI-Instance-Access-macOS.command
./Install-OCI-Instance-Access-macOS.command
```

The remaining release assets—including `OCI-Instance-Access-App-*`, the Python
wheel, and the JSON/signature pairs—are verified installation and update
payloads used by the launchers or macOS installer. Users do not launch those
files directly.

## Update security

The launchers and macOS installer embed an Ed25519 public key and accept only
matching signed manifests. They verify package SHA-256 digests and permit
downloads only from approved GitHub HTTPS hosts. Archive paths and links are
validated before extraction, and the last verified installed version is kept
when an update cannot be verified. The macOS installer creates the runnable app
locally, avoiding distribution of an unnotarized application bundle.

OCI configuration, session tokens, signing keys, source code, logs, and local
runtime data are not published in this repository.
