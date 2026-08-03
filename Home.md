<div align="center">

# Rift

**A fast, animated tiling window manager for macOS.**

[![CI](https://img.shields.io/github/actions/workflow/status/acsandmann/rift/rust.yml?style=flat-square&label=build)](https://github.com/acsandmann/rift/actions/workflows/rust.yml)
[![License](https://img.shields.io/github/license/acsandmann/rift?style=flat-square)](https://github.com/acsandmann/rift/blob/main/LICENSE)
[![Matrix](https://img.shields.io/matrix/rift%3Amatrix.org?style=flat-square&label=chat)](https://matrix.to/#/#rift:matrix.org)

*macOS window management with layouts, workspaces, animations, and a little more breathing room.*

</div>

> [!IMPORTANT]
> Rift is in active development. It is generally stable, but there is not yet an official release—expect configuration and behavior to continue evolving.

## What is Rift?

Rift is a tiling window manager built specifically for macOS. It combines keyboard-driven layouts with native macOS behavior, including support for **Displays have separate Spaces**, trackpad workspace gestures, and fullscreen on one display while working on another.

It is designed to feel responsive and practical rather than prescriptive: choose a traditional tree, bsp, master-stack, scrolling, or stack layout, then tune the behavior to match the way you work.

### Highlights

| | | |
|:---:|---|---|
| ⚡ | **Responsive** | Native-feeling focus changes and performant animations |
| 🧩 | **Flexible layouts** | Traditional, bsp, master-stack, scrolling, and stack modes |
| 🖥️ | **Multi-display aware** | Use separate Spaces and fullscreen one display independently |
| 🎛️ | **Hot reloadable** | Change your configuration without restarting Rift |
| 🔌 | **Integration-friendly** | JSON-over-Mach IPC, `rift-cli`, Rust, and Lua clients |
| 🛡️ | **Low friction** | No need to disable SIP |

## Install Rift

### Homebrew

```sh
brew install acsandmann/tap/rift
```

Install and start Rift as a per-user `launchd` service:

```sh
rift service install
rift service start
```

macOS may ask for Accessibility permission. Grant it in **System Settings → Privacy & Security → Accessibility**, then restart the service:

```sh
rift service restart
```

To try Rift without installing a service, run:

```sh
rift
```

### Build from source

```sh
git clone https://github.com/acsandmann/rift.git
cd rift
cargo build --bins --release
./target/release/rift
```

Or install the locally built binary as a service:

```sh
cargo run --bin rift --release service install
cargo run --bin rift --release service start
```

> [!TIP]
> After Rift starts, press **⌥ Z** (`Alt + Z`) to activate the current macOS Space. This is the default `toggle_space_activated` hotkey; Rift must be activated before it begins managing windows.

## First steps

1. **Start Rift** using Homebrew or a source build.
2. **Grant Accessibility permission** when macOS requests it.
3. **Activate the current Space** with `⌥ Z`.
4. **Create a configuration** at `~/.config/rift/config.toml`.
5. **Reload and experiment** with layouts, gaps, keybindings, and workspace behavior.

Copy the default configuration as a starting point:

```sh
mkdir -p ~/.config/rift
cp rift.default.toml ~/.config/rift/config.toml
```

If you installed Rift through Homebrew, use the copy of `rift.default.toml` from the [repository](https://github.com/acsandmann/rift/blob/main/rift.default.toml) or start with only the settings you want to customize.

## Explore the wiki

| Start here | Go deeper |
|---|---|
| [Quick Start](Quick-Start) — installation and first launch | [Configuration reference](Config) — every setting, layout, and keybinding |
| [CLI reference](CLI) — query, control, subscribe, and persist layouts | [Integrations](Integrations) — SketchyBar, Rust, Lua, and Mach IPC clients |
| [Project README](https://github.com/acsandmann/rift) — features, status, and community | [Issue tracker](https://github.com/acsandmann/rift/issues) — bugs, ideas, and fixes |

<details>
<summary><strong>Useful commands</strong></summary>

```sh
# Inspect Rift's current state
rift-cli query workspaces
rift-cli query windows
rift-cli query displays

# Control windows and workspaces
rift-cli execute window focus left
rift-cli execute workspace switch 2

# Watch for workspace changes
rift-cli subscribe mach workspace_changed
```

See the [full CLI reference](CLI) for all query, execute, subscription, service, and layout-persistence commands.

</details>

## Community

Rift is developed in the open. Join the [Rift Matrix room](https://matrix.to/#/#rift:matrix.org) for discussion, configuration help, and announcements, or open an [issue](https://github.com/acsandmann/rift/issues) when you find a bug or have an idea.

<div align="center">

**Make your windows fit the way you think.**

</div>
