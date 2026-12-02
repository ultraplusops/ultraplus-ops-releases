# UltraPlus Ops releases

Downloads for **UltraPlus Ops**, a local-first desktop workspace for infrastructure work. It brings
together SSH and SFTP, Amazon S3 and EC2, and Kubernetes, with clear production markers and
confirmations for consequential actions.

This repository holds release files only. The source code is private.

**Status:** free beta. No release is published here yet.

## Requirements

- Linux on x86_64. Tested on Ubuntu 24.04.
- The `.deb` is for Ubuntu and Debian-based systems with WebKitGTK 4.1.
- The AppImage runs on most current distributions.
- Windows and macOS builds are not published yet.

## Install

Download the files from the [latest release](../../releases/latest), then either:

```bash
sudo apt install ./ultraplus-ops_X.Y.Z_amd64.deb
```

or run the AppImage directly:

```bash
chmod +x ultraplus-ops_X.Y.Z_amd64.AppImage && ./ultraplus-ops_X.Y.Z_amd64.AppImage
```

## Check a download

Each release lists the SHA-256 of every package in `SHA256SUMS.txt`. Check the file you
downloaded before installing it:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## Updates

- The app checks this repository's latest release for a newer version a minute after it starts
  and then once a day. You can turn this off in Settings → About.
- It installs an update only when you click **Install**, and it never restarts by itself.
- Every package is signed. Each `.sig` file in a release is a minisign signature, bound to its
  version. The app refuses a package that is unsigned, altered, signed for another version, or
  older than the one you have.
- The update key ID is `5EE8B2041262578C`. Its public key is:

```text
RWSMV2ISBLLoXsNo/ItLStyZur/fEu8Ijp7ykmnZthwmcstxNQEep1y4
```

The update check sends nothing about you or your systems; see [PRIVACY.md](PRIVACY.md).

## Licence and privacy

- UltraPlus Ops is proprietary software, free during the beta, under the [EULA](EULA.md).
- The app is local-first: no telemetry, no analytics, no account for the free plan.
- [PRIVACY.md](PRIVACY.md) lists exactly what it connects to.
- Each release includes `THIRD_PARTY_NOTICES.txt` for the open-source software it contains.

## Report a security issue

Email **security@ultraplusops.com** with "Security" in the subject. Please do not open a public
issue for a vulnerability.
