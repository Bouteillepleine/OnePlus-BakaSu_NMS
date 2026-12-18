# Building it yourself


Actions → Build and Release OnePlus Kernels → Run workflow. Root option:

```json
[{"type":"BAKASU","hash":"main"}]
```

`hash` takes a BakaSU branch, tag or SHA. On the first run, enable Force toolchain sync (auto-on for releases) to fill the toolchain cache.

`op_target_model` picks configs by name or prefix. `OP-SNAPDRAGON` builds the 6.12.69, 6.12.81 and 6.12.92 kernels for the six Snapdragon 6.12 devices; `OP15` builds only the OnePlus 15's 6.12.23 and 6.12.58 kernels.

A 6.12.69 target also builds the 6.12.81 and 6.12.92 kernels for the same firmware; untick `same_firmware_kernels` to build it alone.

`susfs_ref` picks the [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) ref: `pinned` (default) builds the commits in [`.github/pins.json`](../.github/pins.json), which also pins the root manager, `auto` follows each device's gki branch, a 40-char SHA picks one commit, `off` builds without SUSFS. SUSFS v2.3.0 and v2.4.0 are accepted. A newer one fails the build instead of producing a half-patched kernel; the pins move only once the weekly canary builds upstream green.
