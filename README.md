# kpkg

Package manager and repository generator for kOS (`pkg.krumpy.xyz`).

## Layout

- `client/kpkg.k` — HTTP/TCP package client for kOS (`update`, `list`, `install`, `upgrade`, `repo`)
- `server/kpkg-gen.py` — static repository index, JSON manifest, and web UI generator
- `server/meta.json` — package metadata
- `server/setup-arch-kpkg.sh` — Arch Linux nginx host setup

## Usage inside kOS

```sh
kpkg update
kpkg list
kpkg install kfetch
kpkg upgrade
```
