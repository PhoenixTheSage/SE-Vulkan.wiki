# Testing

## Managed tests

```powershell
dotnet run --project Tests/BootstrapTests -c Release -- <Bin64>/SpaceEngineers.exe
dotnet run --project Tests/RenderProtocolTests -c Release
dotnet run --project Tests/InteropTests -c Release -- <Bin64>
dotnet run --project Tests/ShaderCompilerTests -c Release -- Assets/Tools/win-x64 <Bin64>/../Content/Shaders
```

## Native tests

`./scripts/build-native.ps1 -Test`, or `ctest --test-dir Native/build -C Release`, covers GPU pixels, resource lifetime, LCD, light and shadow passes and Windows HWND capture. GPU tests skip (exit code 77) on hosts without a Vulkan 1.4 device.

## In-game startup harness

`Tests/WindowsStartupHarness` launches the game through a portable copy of Pulsar and records evidence under `TestResults/WindowsStartup/<run>` or the run folder you pass:

- `Run-Isolated.ps1` runs the locally built plugin: native menu capture, Display cancel check, shader status and a clean exit.
- `Run-HubInstall.ps1 -HubManifest <Plugins/Vulkan.xml>` installs the plugin the way PluginHub does (GitHub source build plus the release asset zip) and runs the same checks. It prints `HUB_INSTALL_PASSED` on success.

Each run leaves several hundred MB; delete old run folders.

## Render message coverage

Rebuild the message registry against the current game with:

```powershell
./scripts/update-coverage.ps1 -GameCodeRoot <decompiled game root>
```

## In-game diagnostics

Shift-F11 shows the stock timing screen drawn through Vulkan. Keen's FPS, simulation and network values are kept; the DX11 GPU-load row shows the latest Vulkan GPU frame time. Developer-mode cycling adds a Vulkan page with CPU phase timings and draw counts.
