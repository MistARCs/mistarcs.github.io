<div align="center">

# MistARCs

**Zero-knowledge distributed storage.**
Encrypt locally, split every file with erasure coding and spread the pieces across
storages you choose. Lose some of them, and you still get your data back.

[![Status: public alpha](https://img.shields.io/badge/status-public%20alpha%20·%20for%20testing%20only-f59e0b)](https://github.com/MistARCs/code/blob/main/ALPHA.md)
[![Written in Rust](https://img.shields.io/badge/core-Rust-b7410e)](https://github.com/MistARCs/code)
[![Project page](https://img.shields.io/badge/web-mistarcs.github.io-2ea44f)](https://mistarcs.github.io)

[Project page](https://mistarcs.github.io) ·
[Source code](https://github.com/MistARCs/code) ·
[Known limits](https://github.com/MistARCs/code/blob/main/ALPHA.md) ·
[Build progress](https://mistarcs.github.io/#progress)

</div>

---

> [!WARNING]
> **Public alpha, for testing only.** MistARCs works and has been tested against
> real storages, but there has been no external security audit, formats may still
> change and there are no signed releases yet. Use throwaway data and keep your
> originals elsewhere. Details: [ALPHA.md](https://github.com/MistARCs/code/blob/main/ALPHA.md).

## How it works

```text
file ──► segments (4 MiB, in RAM) ──► encrypt (XChaCha20-Poly1305, key per file)
     ──► erasure code (Reed-Solomon, k of n) ──► n fragments ──► n storages
```

- **Any `k` of `n` fragments restore a file**: `n - k` storages may fail at once.
- **Zero knowledge**: fragments are encrypted before they leave your machine;
  their names are random GUIDs and their headers look like random data.
- **Your choice of storages**: S3, SMB, WebDAV, FTP, SFTP, IMAP mailboxes,
  Google Drive, OneDrive and more, each one a plugin (sandboxed WASM or native),
  at four different providers at least.
- **Self-healing**: `health` and `scan` find missing or broken fragments,
  `repair` recreates them; a storage that stops answering is marked down and
  its fragments can be moved elsewhere with one command.
- **Placement with care**: spread by jurisdiction and by site (storages that
  fail together), weighted by measured speed.
- **Database on the storages**: master key and catalog are mirrored to the
  storages, found only with the master password plus a codeword or YubiKey;
  on a new computer these and your storage accounts bring everything back.

## What works today

| Area | Status |
|------|--------|
| Core engine | erasure coding, encryption, repair, dead-storage detection, parallel queues per storage, virtual file system |
| Storages | Local/NAS, S3, SMB, WebDAV, FTP, SFTP, IMAP, Google Drive, OneDrive (Telegram, Dropbox: live test pending) |
| Security | Argon2id vault, key slots, encrypted catalog, database mirrored on the storages, YubiKey and TPM unlock aid, file plaintext only in locked worker processes; privacy mode: encrypted stick file, decoy database, uniform containers |
| Platforms | command line and interactive shell on Windows and Linux (static build, runs in Tails), Tor / SOCKS5, APT repository for Debian, Ubuntu and Tails (alpha test channel) |

The full, honest status with every open point is on the
[build-progress board](https://mistarcs.github.io/#progress).

## Try it

Debian, Ubuntu and Tails: the signed APT repository (alpha test channel), see
[MistARCs/apt](https://github.com/MistARCs/apt). Otherwise build it from source
(Rust toolchain required):

```sh
git clone https://github.com/MistARCs/code.git
cd code
cargo build --release -p mistarcs
```

Then follow the [README of the source code](https://github.com/MistARCs/code#readme):
`mistarcs init`, add storages with `mistarcs account add <kind>`, and
`mistarcs put` / `mistarcs get`.

## Feedback

Issues and test reports are welcome on
[GitHub](https://github.com/MistARCs/code/issues). Please include
`mistarcs version` and the storage kinds involved, and never post passwords,
tokens, codewords or `vault.json`.

## About this repository

This repository holds the project page at
[mistarcs.github.io](https://mistarcs.github.io) (static HTML, served by GitHub
Pages). The software lives in [MistARCs/code](https://github.com/MistARCs/code).

---

<div align="center">

Maintained by [extr3m.IT](https://it.extr3m.de) ·
*Leave no local trace. Trust no single node.*

</div>
