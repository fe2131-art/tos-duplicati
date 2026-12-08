# Duplicati for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Duplicati](https://github.com/duplicati/duplicati) — a free backup
tool: encrypted, incremental backups to a destination you choose
(local folder, USB drive or cloud storage), with scheduling, restore
and monitoring in the web UI — for TerraMaster NAS devices running
TOS 7.0+.

Single container. Packaged from the official Duplicati Docker image on
Docker Hub, `duplicati/duplicati:2.4.1.2-stable`.

## License

The Duplicati **core is MIT licensed** (see `upstream-LICENSE.txt`,
the project's own LICENSE file). Some components bundled in the image
are **not** MIT: content under the project's `proprietary/` directory
is under the **Duplicati Inc Software license**, which requires a
valid Duplicati Inc subscription for production use. The shipped image
contains those proprietary components
(`Duplicati.Proprietary.*` assemblies), so this package is
**MIT (core) plus subscription-gated proprietary components** — not
pure MIT. The listing text says so.

## First run

Duplicati has **no default password**. On first start the server prints
a one-time sign-in link in the container log; open it to sign in, then
set your own password. The local database is stored **unencrypted by
default**; back up the TOS data folder with the rest of the NAS data.
Backup destinations are chosen in the web UI — no destination is
included with the package.

## Package contents

The submitted package (`duplicati-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `duplicati-fe2131art.lang` | Multilingual listing text (26 languages) |
| `duplicati-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`duplicati/duplicati:2.4.1.2-stable` (multi-architecture:
`linux/amd64` + `linux/arm64`), pinned to a fixed version tag.
Only the Web UI port is published (18117 → 8200). The image ships
no healthcheck of its own, so the compose adds one: a curl probe of
the server's own `/` page (the image ships curl, no wget).

## Rebuilding

`build_packages.py` rebuilds the submitted package deterministically
from `src/duplicati/` — rebuilding the same sources reproduces the
same sha256 for both archives:

```sh
python3 build_packages.py
```

Submitted digests:

- x86_64: `a8b04a12a0c74c20984ed02d73dd5e7869c3dce9b216d57e7a5a6de8bc2bb6c7`
- aarch64: `1c67533677b12d3f4407f12235a10e8e3565742d607b94fa685b75953dce1cdd`
