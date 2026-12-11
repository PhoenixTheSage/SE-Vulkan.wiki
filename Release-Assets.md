# Release assets

The native library, compiled shaders, stock shader catalog, DXC/SPIRV-Tools and media runtime are not in git. PluginHub installs get them as one zip per platform from a GitHub release named `assets-<version>`.

## How installs use them

The hub manifest declares one asset per platform:

```xml
<Asset Name="RuntimeWindows" Url="…/se-vulkan-assets-win-x64.zip" Sha256="…" Extract="true" Placement="Bin" Platforms="Windows" />
<Asset Name="RuntimeLinux"   Url="…/se-vulkan-assets-linux-x64.zip" Sha256="…" Extract="true" Placement="Bin" Platforms="Linux" />
```

When the plugin loads, Pulsar downloads the zip for the running platform, checks its SHA-256 and extracts it next to `plugin.dll`, where the plugin already looks for its assets.

## Publishing a release

1. Build the native libraries from the commit being pinned:
   ```powershell
   ./scripts/build-native.ps1 -Configuration Release
   ./scripts/build-native.ps1 -Configuration Release -CrossLinux
   ```
2. Package:
   ```powershell
   python scripts/package-assets.py --tag assets-<version> --native-win Native/build/Release/se_vulkan_native.dll --native-linux Native/build-linux/libse_vulkan_native.so
   ```
   This writes `dist/se-vulkan-assets-{win-x64,linux-x64}.zip` and `dist/release-manifest.json`. It refuses a native library missing any declared export. The zips are byte-reproducible.
3. Upload the two zips and the manifest to the `assets-<version>` release.
4. Copy each archive's URL and SHA-256 from `release-manifest.json` into the hub manifest, and set `Commit` to the same source commit.
5. Check the install with `Run-HubInstall.ps1` (see [[Testing]]).

## Rules

- Never replace an asset under an existing tag; installed hashes would stop matching. A new build gets a new tag.
- A new native build, shader catalog or media runtime needs a new release and new hashes in the hub manifest.
