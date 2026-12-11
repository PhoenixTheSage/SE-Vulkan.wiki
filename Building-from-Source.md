# Building from source

## Requirements

- .NET SDK 10 (builds both `net48` and `net10.0`)
- Visual Studio C++ Build Tools (C++20) and CMake 3.24+
- For media: MSYS2 MINGW64 and NASM; see [native media](https://github.com/PhoenixTheSage/SE-Vulkan/blob/main/Docs/NativeMedia.md)

Vulkan headers, volk, VMA, DXC, SPIRV-Tools and SPIRV-Reflect are pinned and fetched by CMake. No Vulkan SDK is needed.

## Build

1. **Local paths.** Run `python setup.py`, or set `Bin64` and `Pulsar` in `Directory.Build.props.user` (see below).
2. **Native library and shaders:**
   ```powershell
   ./scripts/build-native.ps1 -Configuration Release -Test -Deploy
   ```
3. **Media runtime** (optional; `-CrossLinux` for Linux):
   ```powershell
   ./scripts/build-media.ps1
   ```
4. **Stock shader catalog** from the installed game:
   ```powershell
   ./scripts/build-shader-suite.ps1 -GameBin '<Bin64>' -Package
   ```
5. **Managed plugin:**
   ```powershell
   dotnet build Vulkan.sln -c Release
   ```
   This deploys both targets with their `Assets` to Pulsar (see Deployment). Add `-p:RunPostBuildEvent=Never` to skip deployment.

## Linux

Native build on Linux:

```sh
cmake -S Native -B Native/build -DCMAKE_BUILD_TYPE=Release
cmake --build Native/build --target se_vulkan_native sevk_smoke
ctest --test-dir Native/build
```

Cross-build from Windows with pinned Zig 0.14.1:

```powershell
./scripts/build-native.ps1 -CrossLinux -Configuration Release -Deploy
./scripts/build-linux-tools.ps1 -Deploy
```

Linux assets go to `Assets/Native/linux-x64`, `Assets/Shaders/Compiled` and `Assets/Tools/linux-x64` (`bin/dxc`, `bin/spirv-val`, `lib/*.so`). Upstream DXC needs glibc 2.34. `python scripts/verify-native-assets.py` checks architecture and exported functions.

## Pulsar source development

Register the repository and `Vulkan.xml` with Pulsar `-sources`. Source builds need the native and shader assets before startup; set `SE_VULKAN_ASSET_DIR` to the repository's absolute `Assets` folder if Pulsar's source cache cannot find them.

## Version

The plugin version lives in `Version.Build.props` (committed). Bump it there.

## Local paths

`Directory.Build.props` declares two overridable folders:

- `Bin64`: the folder containing `SpaceEngineers.exe`
- `Pulsar`: the Pulsar folder the build deploys into

Put overrides in `Directory.Build.props.user` (not committed). `setup.py` writes that file with auto-detected paths and keeps any other overrides in it. Empty paths are auto-detected:

- **Bin64:** Steam App 244850's install location, then `libraryfolders.vdf`, then the default library. On Linux, the usual Steam and Flatpak locations.
- **Pulsar:** `<GameRoot>/Pulsar` first, then `%AppData%\Pulsar` on Windows or `$XDG_CONFIG_HOME/Pulsar` (`~/.config/Pulsar`) on Linux.

The build fails if `Bin64` can't be resolved and only warns if Pulsar is missing. Visual Studio 17 MSBuild can host `net48` only; `dotnet build` builds both targets.

## Deployment

Each successful build copies the plugin to Pulsar's `Local` folder:

| Target | Deployed to |
|---|---|
| `net48` | `<Pulsar>/Legacy/Local/Vulkan/` |
| `net10.0` | `<Pulsar>/Interim/Local/Vulkan/` |

The DLL becomes `plugin.dll`, its symbols `plugin.pdb`, and the repository's `Vulkan.xml` becomes `plugin.xml`. Interim falls back to the Legacy folder when `<Pulsar>/Interim` doesn't exist. `<Pulsar>/Modern` is Space Engineers 2 and is never used.
