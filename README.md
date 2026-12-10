# Omarchical Impulse — Control Center

The Illogical Impulse control center, running alongside Omarchy without replacing
its bar, window manager, or desktop.

Plugin ID: `omarchical-impulse.control-center`.

## What it does

- Opens an Android-style quick-settings panel by hovering over the ii bar icon
  for 400 ms or clicking it.
- Provides in-panel Wi-Fi, Bluetooth, microphone, volume, and night-light controls.
- Includes notifications, a calendar, a persistent to-do list, and editable world
  clocks. Use the panel's edit mode to choose from 17 quick-toggle types.
- Runs independently of the optional MPRIS and Workspaces widgets.

The calendar is a local month view, not a cloud-calendar integration. Device
controls depend on the corresponding system services and hardware.

## How it works

Omarchy loads a small bar button. The separate
[Omarchical Impulse Runtime](https://github.com/tslove923/omarchical-impulse-runtime)
starts the actual upstream sidebar in its own QML namespace. This plugin no
longer owns that process. MPRIS and Workspaces can use the runtime without
installing Control Center.

Only enabling Control Center starts ii's notification server. Installation
hands notification ownership over from Omarchy; unrelated notification daemons
are reported as conflicts rather than killed. The runtime does not start a
second desktop, wallpaper manager, or full bar.

## Install

Install the shared runtime first (follow its README), then run as your normal
Omarchy desktop user from a permanent checkout:

```sh
git clone https://github.com/tslove923/omarchy-ii-control-center.git
cd omarchy-ii-control-center
./bin/install
```

The installer preserves a configuration backup, retains existing widget settings,
and refuses to overwrite an unrelated plugin directory. It restarts Omarchy and
verifies the newly running runtime build. Run `./bin/install` again after updates;
a plugin rescan alone can leave stale compiled QML running.

NetworkManager, BlueZ, PipeWire, and other backends must be available for their
respective controls. Optional tools and services are listed in
[runtime dependencies](https://github.com/tslove923/omarchical-impulse-runtime/blob/main/docs/DEPENDENCIES.md).

## Configuration and data

Add or position **Omarchical Impulse Control Center** in Omarchy's bar settings.
The panel's own edit mode configures quick toggles and world clocks.

The default private profile is `~/.local/state/omarchy/ii-native/`. It contains
panel settings, to-dos, clocks, notification history, and the runtime log;
Omarchy's own configuration is kept separate. `II_NATIVE_HOME` selects a different
profile. This data path intentionally stays stable across plugin-name changes.

```sh
./bin/ii-control-center status
./bin/ii-control-center open
./bin/ii-control-center close
./bin/uninstall
```

Uninstall removes this element, restores notification ownership changed by its
installer, and preserves unrelated edits and user data. MPRIS, Workspaces, and
the shared runtime remain installed. See [Installation details](docs-INSTALL-NOTES.md).

## Source and development

Original source, canonical adapters, provenance hashes, and native smoke tests
now live in the shared runtime repository. This repository contains only the
Control Center bar adapter and its runtime-routing helpers. Original icon bytes
and upstream UI are preserved. This is development software, with no tagged
stable release. See the runtime verification document for tested limitations.
