# kpkg

Package manager client and static repo generator for kOS (`pkg.krumpy.xyz`).

- `client/kpkg.k`: HTTP/TCP client (`update`, `list`, `install`, `upgrade`, `repo`)
- `server/kpkg-gen.py`: generates `index.txt`, `packages.json`, and the web UI
- `server/meta.json`: package metadata
- `server/setup-arch-kpkg.sh`: Arch nginx host setup

Quick commands in kOS:

```sh
kpkg update
kpkg list
kpkg install kfetch
kpkg upgrade
```
