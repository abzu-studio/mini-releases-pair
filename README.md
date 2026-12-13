<div align="center">

# pair

**Pair, connect and trust devices, as a small panel.**<br>
The Bluetooth of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-pair?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-pair/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/pair)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-pair/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

The Agent OS Bluetooth panel: pair, connect, disconnect, trust and forget
devices, and let phones and tablets pair with this PC to play audio through
it.

![pair preview](preview.png)

- **Open it** with Super+` or the Bluetooth rune in [rail](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/rail)
  (top right): it is a module, tiled with the others on their shared
  workspace (`name:modules`), filling its tile (rows span its width, text grows up to 1.5x). Esc closes it.
- **Power switch** in the header turns the radio on and off.
- **My devices:** paired devices, connected first, with battery where the
  device reports it. Connect or Disconnect, Trust (a trusted device may
  connect on its own) and Forget.
- **Search for devices** lists named devices nearby, strongest signal
  first, each with **Pair**. While searching, the PC is also visible and
  pairable as its hostname, so a phone or tablet can find it.
- **Pairing requests** from a phone show the code to compare, with Pair and
  Reject. Keyboards get the code to type in the status line.
- Anything paired while the panel is open is trusted, so it reconnects
  later, with the panel closed.

## Phone and tablet audio

The PC is an A2DP receiver out of the box: BlueZ plus PipeWire's Bluetooth
plugin (in `pipewire-audio`) register the audio sink role, nothing to
configure. Pair the phone, then pick this PC as the speaker on it. Its sound
arrives as a playback stream named after the phone, so it shows in
[fader](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/fader)'s **Now playing** tray like any app: drag it onto the
Music strip (or Game, Chat) to mix it, and WirePlumber remembers that for
the device.

## How it works

One process, open only while you use it: an xdg-shell window laid out for
its tile, drawn into a shared-memory buffer (same stack as fader, no toolkit, no GPU) and a
hand-written D-Bus client on the system bus (`src/dbus.rs`, std
`UnixStream`, no libdbus, no async runtime). It loads BlueZ's objects once
(`GetManagedObjects`), then follows its signals; the panel grows and shrinks
to fit what it shows. While open it is BlueZ's default pairing agent
(`org.bluez.Agent1`, DisplayYesNo). Calls never block the panel: replies
arrive in the same `poll(2)` loop, and the device shows "Connecting…" until
then.

The D-Bus client and the BlueZ model (`src/bluez.rs`) are the crate's
library, which rail links for its icon: it follows the same signals on
its own connection, so no daemon runs for Bluetooth beyond `bluetoothd`. The
bar only watches (its calls carry D-Bus's NO_AUTO_START), so `bluetoothd`
starts when the panel, the companion's tab or a device first needs it, not at
login. A call waits at most 25 s for its reply.

| | pair |
|---|---|
| Closed | nothing running |
| Open | ~5 MB RSS, idle in `poll(2)` |
| In rail | one extra socket in its `poll(2)`; wakes only on BlueZ signals |

Dependencies: `smithay-client-toolkit`, `ab_glyph`, `rustix` (shared with
rail and fader). Runtime: `bluez` (`bluetooth.service`).

## Install

`install.sh` covers it: `bluez` is in `packages/pacman.txt` (bluetoothd
starts on demand over D-Bus), and `tools`
builds `~/.local/bin/pair` and links `pair.desktop` into the launcher.

`pair --preview out.ppm` renders the panel with sample devices, without
Wayland or Bluetooth.

## Remove

```sh
rm ~/.local/bin/pair ~/.local/share/applications/pair.desktop
```

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-pair/releases/latest/download
curl -fLO $u/pair-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
tar xf pair-x86_64.tar.gz && install -Dm755 -t ~/.local/bin pair/pair
```

## Source

This repository is a read-only mirror of
[`tools/crates/pair`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/pair), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
