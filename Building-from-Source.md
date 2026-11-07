# Building from Source

## Requirements

Windows 10 22H2 or 11 (64-bit), Visual Studio 2022 with **Desktop development with C++**, CMake 3.28 or newer, Ninja, Git and [vcpkg](https://vcpkg.io). Set `VCPKG_ROOT` to your vcpkg folder.

## Build

```powershell
./tools/check-toolchain.ps1            # shows what's missing; installs nothing
. ./tools/dev-env.ps1                  # loads the MSVC x64 environment, once per shell
cmake --preset windows-release
cmake --build --preset windows-release
ctest --preset windows-release
./build/windows-release/bin/DSPToolbox.exe
```

The first configure builds the dependencies through vcpkg and downloads Steam Audio, so it takes a while.

| Preset | Use |
|---|---|
| `windows-debug` | Debug, with the audio-thread allocation guard |
| `windows-release` | Release, without ASIO |
| `windows-release-asio` | The published build, with ASIO |
| `rt-check` | Release, with the allocation guard |

## ASIO

```powershell
./tools/fetch-asio-sdk.ps1
cmake --preset windows-release-asio
cmake --build --preset windows-release-asio
```

The script downloads Steinberg's SDK into `third_party/asio-sdk/`, which git ignores. We use the SDK under its GPLv3 option. Never commit its files to this repository: each release's source zip carries the headers it was built with.

![ASIO Compatible](../images/asio-compatible.png)

ASIO is a registered trademark of Steinberg Media Technologies GmbH.

## Make the release zips

```powershell
./tools/make-release.ps1 -Version 0.1.0
```

This writes the app, SDK, source and per-module zips and their checksums to `dist/`. It publishes nothing.

## `dsptb-sofa`

This tool has its own vcpkg manifest, because it needs extra libraries. See `tools/sofa/README.md`.

## If vcpkg fails on a path with spaces

Create a `CMakeUserPresets.json`, which git ignores, that moves the vcpkg install folder:

```json
{
  "version": 6,
  "configurePresets": [
    { "name": "local", "hidden": true,
      "cacheVariables": { "VCPKG_INSTALLED_DIR": "C:/dev/dsptb-vcpkg/${presetName}" } },
    { "name": "windows-release-local", "inherits": ["windows-release", "local"] }
  ]
}
```
