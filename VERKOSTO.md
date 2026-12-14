# Verkosto's lwext4

A fork of [gkostka/lwext4](https://github.com/gkostka/lwext4), used by the
ext4 guest of the Verkosto Wasm workspace filesystem
([verkosto-wasm](https://github.com/verkosto/verkosto-wasm), `prototype/workspace-fs`).

- `master` follows upstream unchanged.
- `verkosto` is `master` plus our fixes, one commit each. The guest builds
  from a pinned commit on this branch.

Each fix is meant to go upstream as its own pull request; its commit message
explains the problem and the change. Like lwext4, the extent and xattr code
is GPL-2.0, so anything built from this branch that includes it is GPL-2.0.
