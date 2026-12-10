<p align="center"><img src="logo.svg" width="120" alt="INS logo"></p>

# INS - Manager

**Internet Network Static - Manager** — a lightweight native Rust download
manager for Windows. Pengelola unduhan ringan berbasis Rust native, dengan
unduhan tersegmentasi dan dialog progres melayang.

Part of the **Internet Network Static (INS)** suite, together with
[INS - Monitor](https://github.com/internet-network-static/ins-monitor).

## Features

- Segmented multi-connection downloads with pause and resume
- Floating progress dialog while the main window rests in the tray
- Portable by design: one exe, no installer, data kept beside the exe
- Browser integration for capturing downloads
- Fully automatic self-updates, guarded by Ed25519 signatures, SHA-256
  verification, anti-downgrade checks, and rollback

## Download

Releases are published on the
[Releases page](https://github.com/internet-network-static/ins-manager/releases).
Unzip and run `INS-Manager.exe`; no installer needed.

## Updates

Installed copies update themselves from this repository's releases. Every
update manifest is signed (Ed25519) and every download is verified against
its SHA-256 hash before installation, with automatic rollback if anything
fails.

## Status

v0.1.0 is in development.
