# Using SE-Vulkan

## Selecting the renderer

1. Use a separate Vulkan-compatible Pulsar profile and enable the Vulkan plugin.
2. In game, select **Display → Renderer → Vulkan**, accept the settings and restart.

DX11 stays the default. The game keeps DX11, with a report, if any of these hold:

- assets, hooks, Vulkan API features or the device are missing or unsupported;
- an enabled plugin is DX11-only.

Plugins that publish the dual-renderer handshake can stay enabled; their DX11 path stays closed while Vulkan renders.

The choice is stored in `Storage/Vulkan.cfg` under the game's user-data folder. The vanilla renderer key still works when the plugin is disabled. Display **Cancel** and rejected or timed-out resolution changes discard the draft. Changing the backend never closes an active world.

## Fallback and recovery

- One unclean Vulkan exit keeps Vulkan.
- A crash counts against Vulkan only if it happened in this plugin (including its native and driver calls) or before the first healthy frame. Game crashes never count.
- After a second counted exit in a row, the main menu asks what to do. DX11 is used for that launch only when the counted exit was the renderer's.
- A driver, plugin or enabled-plugin change clears the fallback. Selecting Vulkan in Display, or **Retry Vulkan next launch**, retries right away.

## Status and reports

The plugin config's **Show Status** and **Write report to log** show what is active, what was observed and why a fallback happened. Validation layers are a next-restart option; whether they are available is reported.

## Smooth Frames

Open **Vulkan → Smooth Frames** from the plugin settings or Anomaly's Vulkan status page.

- The render cap defaults to the monitor's maximum reported refresh. The menu offers refresh steps up to it, the exact maximum (rounded to whole Hz) and **Uncapped**.
- VSync and the presentation path still govern display synchronization.
- **Interpolate motion** (on by default) samples camera and rigid-object transforms between simulation updates. It adds up to one simulation tick of visual delay. Physics and multiplayer timing are unchanged. Bone animation, standalone particles, billboards and HUD markers keep their own update paths.
- On DX11, the standalone Smooth Frames plugin provides the equivalent controls.

## Advanced settings

The Vulkan config's **Advanced** button and Anomaly's **Vulkan → Advanced** page share the rendering and scheduling options in `Storage/Vulkan.cfg`.

- Optimized GPU scene, split two-stage building, asynchronous submission and recording reuse are on by default, also for older configs.
- Options that apply at startup show “Changes require a restart to take effect” until reverted. **Restore optimized defaults** turns the defaults back on.
- An `SE_VULKAN_*` environment variable overrides its option and makes the control read-only.
- Graphics quality, renderer choice and frame caps stay in their usual controls.
