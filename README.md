# panvk-kbase-android (mirror for Tessera)

The PanVK patch stack that [Tessera](https://github.com/daryan044/tessera-linux) builds its
ARM Mali Vulkan driver from (`scripts/gpu/build-panvk.sh`), kept here so Tessera's builds,
F-Droid's included, don't depend on another account's repository.

It is a copy of the files that build reads, taken unchanged from
[zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android)
at commit `cf70e02b918e1864cbcd746a7fefa57b96c673ce`:

- `sources.lock`, the Mesa commit the patches apply to
- `patches/` (common, android, kbase-common, app-loader, wsi, csf, csf-v11, jm-v9, jm-v7, jm-v7-wip)
- `LICENSES/` and `NOTICE.md`, which say how each part is licensed
- `UPSTREAM-README.md`, the original README

All credit for the patches goes to their authors. Changes and issues belong upstream.

## Releases

Each holds one Mesa source archive, unchanged, for builds to fall back on when Mesa's own
servers refuse or don't answer:

- `mesa-5a07217`: the Mesa commit in `sources.lock`, as gitlab.freedesktop.org's archive of it
  (used by `build-panvk.sh`)
- `mesa-26.2.4`: Mesa 26.2.4 as released on archive.mesa3d.org (used by `build-mesa.sh`, the
  Adreno driver)

Tessera checks each against its SHA-256 before building.
