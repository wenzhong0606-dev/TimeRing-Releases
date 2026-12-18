# TimeRing Releases

This public repository hosts **release metadata and distributable packages only** for TimeRing.
The application source code remains in the private [TimeRing repository](https://github.com/wenzhong0606-dev/TimeRing).

## Update manifest

Clients should read the stable manifest from:

`https://raw.githubusercontent.com/wenzhong0606-dev/TimeRing-Releases/main/latest.json`

The manifest is updated only after a release package has been published and verified. A version of `0.0.0` means that no public stable release has been published yet.

## Release assets

Each stable release is published as a GitHub Release in this repository. Windows x64 packages are self-contained ZIP archives. Release notes and SHA-256 checksums accompany each package.

## Privacy and compatibility

- Never upload source code, user databases, personal event media, logs, credentials, or private configuration here.
- The updater must fail safely: network errors or invalid manifests must never prevent offline startup.
- The updater must verify SHA-256 before applying an update and must preserve user data.
