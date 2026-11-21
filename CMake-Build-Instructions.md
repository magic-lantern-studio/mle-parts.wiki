This page describes how to build and install the Magic Lantern parts (`mle-parts`) on Linux using CMake. The CMake builds produce the same files as the autotools builds and install them under `$MLE_ROOT`.

The CMake builds are available for these parts:

| Part | Build directory | Produces |
|------|-----------------|----------|
| props | `Parts/props/linux` | property headers and workprints |
| mediaref | `Parts/mediaref/inventor/build/linux/ivmref-<variant>` | media reference modules |
| roles | `Parts/roles/inventor/build/linux/ivrole-<variant>` | `libivroles` and role modules |
| sets | `Parts/sets/inventor/build/ivset-<variant>` | set modules |
| stages | `Parts/stages/inventor/build/linux/ivstage-<variant>` | stage module |
| actors | `Parts/actors/inventor/build/linux/ivactor_<variant>` | actor modules |

Each part except props is built in three variants: `rehearsal`, `inventor` and `runtime`.

## Prerequisites

### Magic Lantern core

The parts are built against the headers (and libraries) of the Magic Lantern core. Build and install these into `$MLE_ROOT` first, in this order:

1. `mle-core-util`
2. `mle-core-math`
3. `mle-core-dwp`
4. `mle-core-dpp`
5. `mle-core-mlert`

See the CMake build instructions for each of those repositories.

### Environment

`MLE_ROOT` is the Magic Lantern installation directory. If it is not set, the builds use `/opt/MagicLantern`.

```bash
export MLE_ROOT=/opt/MagicLantern
```

Pass the same location as `CMAKE_INSTALL_PREFIX` so the parts are installed next to the core.

### Tools and packages (Ubuntu 24.04)

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake freeglut3-dev libfreeimage-dev \
    libx11-dev libxt-dev libxmu-dev libxi-dev libxpm-dev libmotif-dev
```

`freeglut3-dev` and the Xmu/Xi/Xpm/Motif packages are only needed to build Coin and SoXt. The actors need only `build-essential`, `cmake`, `libfreeimage-dev`, `libx11-dev` and `libxt-dev`.

### Coin and SoXt

The mediaref, roles, sets and stages builds need the Coin and SoXt headers. Props and actors do not. The Ubuntu `libcoin-dev` package has no `Coin.pc`, so the builds look for `Inventor/SoDB.h` and `Inventor/Xt/viewers/SoXtFullViewer.h` with CMake's `find_path`.

The Magic Lantern forks (branch `magiclantern`) are built with CMake:

```bash
git clone --recurse-submodules -b magiclantern https://github.com/magic-lantern-studio/coin.git
cmake -S coin -B coin_build -G "Unix Makefiles" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$HOME/coin_install \
    -DCOIN_BUILD_DOCUMENTATION=OFF -DCOIN_BUILD_TESTS=OFF
cmake --build coin_build --parallel 4
cmake --install coin_build

git clone --recurse-submodules -b magiclantern https://github.com/magic-lantern-studio/soxt.git
cmake -S soxt -B soxt_build -G "Unix Makefiles" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$HOME/soxt_install \
    -DCMAKE_PREFIX_PATH=$HOME/coin_install \
    -DSOXT_BUILD_DOCUMENTATION=OFF -DSOXT_BUILD_TESTS=OFF
cmake --build soxt_build --parallel 4
cmake --install soxt_build
```

> Use `--parallel 4` rather than a bare `--parallel`. A bare `--parallel` starts an unlimited number of jobs and can hang the Coin build.

Add the install locations to `CMAKE_PREFIX_PATH` (see below) so the parts can find the headers. If Coin and SoXt are installed in `/usr/local`, nothing more is needed.

## Build order

The parts depend on each other's installed headers, so build them in this order:

1. props
2. mediaref
3. roles
4. sets
5. stages
6. actors

| Part | Needs in `$MLE_ROOT` (besides the core) | Needs Coin and SoXt |
|------|------------------------------------------|---------------------|
| props | nothing | no |
| mediaref | core headers | Coin, FreeImage |
| roles | props and mediaref headers | Coin, SoXt, FreeImage |
| sets | core headers (roles are used from the source tree) | Coin, SoXt |
| stages | roles and sets headers | Coin, SoXt |
| actors | roles headers | no (needs FreeImage and X11 headers) |

Each build checks for its required headers and stops with an error naming the missing file if something has not been installed yet.

## Building a part

### Props

```bash
cd mle-parts
cmake -S Parts/props/linux -B build/props -G "Unix Makefiles" \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT
cmake --build build/props
cmake --install build/props
```

This installs the 35 property headers to `$MLE_ROOT/include/mle` and the 32 workprints to `$MLE_ROOT/include/workprints`.

### Mediaref, roles, sets, stages and actors

These parts are built the same way. Replace `<variant>` with `rehearsal`, `inventor` or `runtime`, and `<path>` with the build directory from the table at the top of this page.

```bash
cmake -S <path> -B build/<name>-<variant> -G "Unix Makefiles" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$HOME/coin_install;$HOME/soxt_install"
cmake --build build/<name>-<variant> --parallel 4
cmake --install build/<name>-<variant>
```

For example, to build and install all three roles variants:

```bash
for variant in rehearsal inventor runtime; do
    cmake -S Parts/roles/inventor/build/linux/ivrole-$variant -B build/ivrole-$variant \
        -G "Unix Makefiles" \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
        -DCMAKE_PREFIX_PATH="$MLE_ROOT;$HOME/coin_install;$HOME/soxt_install"
    cmake --build build/ivrole-$variant --parallel 4
    cmake --install build/ivrole-$variant
done
```

The directory names are `ivmref-<variant>`, `ivrole-<variant>`, `ivset-<variant>`, `ivstage-<variant>` and `ivactor_<variant>` (the actors use an underscore).

### Debug builds

Use `-DCMAKE_BUILD_TYPE=Debug`. Debug builds define `MLE_DEBUG`, disable optimization, and add a `d` suffix to the output names (for example `Mle3dRoled.so`), as the autotools and Windows builds do. Release and Debug can be installed side by side.

## What gets installed

All paths are relative to `$MLE_ROOT`.

| Part | Libraries | Headers and workprints |
|------|-----------|------------------------|
| props | none | `include/mle`, `include/workprints` |
| mediaref | `Mle2dImageMediaRef`, `Mle3dModelMediaRef`, `Mle3dColorMapMediaRef`, `Mle3dTextureMapMediaRef` in `lib/<variant>` | 8 headers in `include/mle` |
| roles | `libivroles.so` (versioned), `Mle2dRole`, `Mle2dImgRole`, `Mle3dRole` in `lib/<variant>` | 41 headers in `include/mle`, 2 workprints in `include/Parts/roles/workprints` |
| sets | `Mle2dSet`, `Mle3dSet` in `lib/<variant>` | 4 headers in `include/mle`, 2 workprints in `include/Parts/sets/workprints` |
| stages | `MleIvStage` in `lib/<variant>` | `MleIvStage.h`, `ivstage.h` in `include/mle` |
| actors | `Mle2dImageActor`, `Mle3dCameraActor`, `MleEscapeActor` in `lib/<variant>` | 6 headers in `include/mle`, 6 workprints in `include/Parts/actors/workprints` |

`<variant>` is `rehearsal`, `inventor` or `runtime`. Modules are loadable plug-ins: they have no `lib` prefix and are not linked against the Magic Lantern libraries. The symbols are resolved by the player that loads them.

Notes:

- The `runtime` stage does not include `Nudger` and `Snapper`, the same as the autotools build.
- The mediaref `SceneGraph` media reference is not built, the same as the autotools build.

## Uninstalling

Every build has an `uninstall` target that removes the files listed in `install_manifest.txt`:

```bash
cmake --build build/ivrole-rehearsal --target uninstall
```

## Continuous integration

GitHub Actions workflows in `mle-parts/.github/workflows` build these parts on Ubuntu 24.04 (Release and Debug) and upload the installed files as artifacts. Each workflow downloads the artifact of the previous one, so the chain mirrors the build order above.

| Workflow | Downloads | Uploads |
|----------|-----------|---------|
| `continuous-integration-props-ubuntu-24.04.yml` | none | `mle-parts-props-ubuntu-24.04` |
| `continuous-integration-mediaref-ubuntu-24.04.yml` | `mle-core-mlert-ubuntu-24.04-<type>` | `mle-parts-mediaref-ubuntu-24.04-<type>` |
| `continuous-integration-roles-ubuntu-24.04.yml` | mediaref and props | `mle-parts-roles-ubuntu-24.04-<type>` |
| `continuous-integration-sets-ubuntu-24.04.yml` | roles | `mle-parts-sets-ubuntu-24.04-<type>` |
| `continuous-integration-stages-ubuntu-24.04.yml` | sets | `mle-parts-stages-ubuntu-24.04-<type>` |
| `continuous-integration-actors-ubuntu-24.04.yml` | roles | `mle-parts-actors-ubuntu-24.04-<type>` |

`<type>` is `Release` or `Debug`. The workflows build Coin and SoXt from the Magic Lantern forks and cache the result until the forks change.

Windows builds (Visual Studio 2022) exist for props and mediaref. They use msbuild, not CMake, and are described separately.

## Troubleshooting

| Message | Cause and fix |
|---------|---------------|
| `Could not find .../include/mle/<header>.h` | A previous part or core component is not installed in `$MLE_ROOT`. Install it first (see Build order). |
| `Could not find Inventor/SoDB.h` | Coin headers not found. Install Coin and add its prefix to `CMAKE_PREFIX_PATH`. |
| `Could not find Inventor/Xt/viewers/SoXtFullViewer.h` | SoXt headers not found. Install SoXt and add its prefix to `CMAKE_PREFIX_PATH`. |
| `Could not find FreeImage.h` (mediaref) or `fatal error: FreeImage.h: No such file or directory` (roles, actors) | Install `libfreeimage-dev`. |
| `fatal error: X11/Intrinsic.h: No such file or directory` | Install `libx11-dev` and `libxt-dev`. |
