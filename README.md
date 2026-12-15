# Cua Driver for Linux

> Independent community bundle. Not an official DeepSeek Harness or Cua
> project. Cua Driver is maintained separately by Cua AI, Inc.

A configuration-only DeepSeek Harness (DSH) bundle that connects the
[Cua Driver](https://github.com/trycua/cua/tree/main/libs/cua-driver) MCP server
to a Linux desktop session.

It inserts one `@deepseek-ai/dsh-mcp-client` row. The model receives Cua
Driver's own tool catalog as `mcp__cua-driver__*`; no Host or Client code is
bundled.

Repository: <https://github.com/juanpimg/dsh-plugin-cua-driver-linux>
Upstream proposal: <https://github.com/deepseek-ai/deepseek-harness/discussions/15720>
Release: <https://github.com/juanpimg/dsh-plugin-cua-driver-linux/releases/tag/v0.1.0>

## Requirements

- DSH `^0.3.0-rc.2` (tested with `0.3.0-rc.2`).
- Linux with an unlocked graphical session.
- Cua Driver installed, with its executable available as `cua-driver` on
  `PATH`, or `CUA_DRIVER_BIN` exported before DSH starts.
- On KDE Plasma Wayland, the optional KWin target helper loaded as described
  below. X11 and other compositors do not use the KWin helper, but still need a
  working Cua Driver backend; this bundle was only exercised on KDE Wayland.

## Install

1. Install Cua Driver using the [upstream instructions](https://github.com/trycua/cua/tree/main/libs/cua-driver):

   ```sh
   /bin/bash -c "$(curl -fsSL https://cua.ai/driver/install.sh)"
   cua-driver --version
   ```

   If `cua-driver` is not on the `PATH` of the process that starts DSH, point
   `CUA_DRIVER_BIN` at the binary, for example:

   ```sh
   export CUA_DRIVER_BIN="$HOME/.cua-driver/packages/current/cua-driver"
   ```

2. On KDE Plasma Wayland, load the KWin target helper. The upstream helper
   provides trusted KWin window identity/state and the protocol-2 input gate;
   Cua Driver uses it for exact window capture and target activation.

   Follow the [KWin helper README](https://github.com/trycua/cua/blob/main/libs/cua-driver/kwin-target-helper/README.md)
   and its distribution packages. On Arch/CachyOS the matching packages we
   needed were `base-devel`, `cmake`, `extra-cmake-modules`,
   `kf6-kcoreaddons`, `qt6-base`, and `kwin`. Then run the upstream
   `./install.sh`, which builds against the running KWin, installs system-wide
   and runs `cua-driver kwin-capture on`.

   If you cannot use the system-wide install (for example, no root), an
   equivalent user-local route was verified on CachyOS with KWin 6.8.4:

   ```sh
   git clone --depth 1 --filter=blob:none --sparse \
     https://github.com/trycua/cua.git /tmp/cua
   git -C /tmp/cua sparse-checkout set libs/cua-driver/kwin-target-helper
   cd /tmp/cua/libs/cua-driver/kwin-target-helper

   # If extra-cmake-modules is not installed system-wide, point ECM_DIR at
   # an extracted copy of the distribution package, then configure:
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
     -DECM_DIR=/path/to/extra-cmake-modules/share/ECM/cmake
   cmake --build build --parallel

   install -Dm755 build/bin/kwin/effects/plugins/cua_kwin_target_helper.so \
     "$HOME/.local/lib/qt6/plugins/kwin/effects/plugins/cua_kwin_target_helper.so"
   cua-driver kwin-capture on
   cua-driver kwin-capture status
   ```

   The user-local path is only picked up when KWin/Qt searches
   `$HOME/.local/lib/qt6/plugins` (our CachyOS session already had it in
   `QT_PLUGIN_PATH`). If `kwin-capture status` reports the helper as installed
   but not loaded, use the upstream `./install.sh` system-wide path or ensure
   that plugin directory is in Qt's plugin search path. Rebuild the helper
   after a KWin or Qt upgrade: it is ABI-specific.

   `cua-driver kwin-capture status` should include
   `kwin window capture: on` and `kwin helper: loaded`.

3. Install this directory in DSH: open **Plugins → Add plugin** and select the
   directory containing this `package.json` (or install the published package
   when available). If the bundle is enabled, start a **new session**.

   If your profile already has a hand-written MCP server named `cua-driver`,
   remove or disable it first. `dsh-mcp-client` rejects duplicate
   `serverName` values in the same scope.

## Verify

In a new session, check the MCP server first:

```text
Call mcp__cua-driver__health_report
```

On the tested KDE Wayland setup it reports the accessibility tree (`AT-SPI`),
KWin screen capture, and the Wayland backend as available when the helper is
loaded. Then discover a window and act:

```text
mcp__cua-driver__list_windows
mcp__cua-driver__get_window_state   (target: the window from list_windows)
```

The first foreground input on KDE may show the desktop portal's remote-control
permission prompt. Approve it for the session (or permanently, if you choose).
The prompt is owned by KDE/xdg-desktop-portal, not by this bundle.

In the verified session, clicking a coordinate in a KCalc window succeeded
with `delivery_mode: "foreground"` after the window was focused, and a
`press_key` call delivered a key through libei. Background AT-SPI actions may
also work; verify the window state after every action rather than assuming a
delivered call changed the app. A locked desktop rejects or cannot deliver
input.

## Scope and limitations

- **MCP tools only.** DSH's built-in Computer use UI (`ui-cua`), settings page,
  application consent page, live previews and the `ctx.cuaAccess`/CUA event
  surface are not enabled by this bundle. The bundle does not mount
  `dsh-computer-use` or either experimental `cua-driver-*` provider.
- **Linux-only.** The inserted row is disabled on other platforms by
  `disabled: !!js process.platform !== 'linux'`; macOS and Windows have DSH's
  built-in Computer use.
- **External prerequisites stay external.** Cua Driver installation,
  permissions, updates, the KDE portal prompt and the KWin helper are owned by
  upstream. This bundle only configures the stdio MCP connection and sets
  `CUA_DRIVER_RS_ENABLE_WAYLAND=1` in the server's environment.
- **Full-desktop capture caveat.** In our remote CachyOS session,
  `get_desktop_state` returned a black image even with the session unlocked;
  `get_window_state` captured the target window correctly and was used for
  verification.
- **No stability promise for Cua Driver tools.** The tool catalog comes from
  the installed Cua Driver version (`0.73.7` was tested).

## Tested configuration

| Component | Version / session |
|---|---|
| DSH | `0.3.0-rc.2` |
| OS | CachyOS Linux |
| Desktop | KDE Plasma 6.8.4, Wayland |
| Cua Driver | `0.73.7` (x86_64-unknown-linux-gnu) |
| KWin helper | protocol 2, loaded and set to start with KWin |

Verified end to end: MCP server startup from DSH, `health_report`, window
enumeration, AT-SPI window tree, targeted window screenshot, pointer input,
keyboard input and fresh-state verification in KCalc.

## Files

- `cordis.patch.yml` — enables the `cua-driver` MCP server.
- `locale/{en,es}.json` — Plugin Manager title and description.
- `docs/DETAIL*.md`, `docs/preview.svg` — detail-page illustration.
- `icon.svg` — bundle icon.

## License

MIT. Cua Driver is a separate MIT-licensed project by Cua AI, Inc.
