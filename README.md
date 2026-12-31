<div align="center">
  <img src="docs/images/lantana-orb-logo.svg" alt="Aeropantinum lantana bubble orb logo" width="220" />
  <h1>Aeropantinum</h1>
  <p><strong>An (aero) shell for Wayland compositors</strong></p>
</div>

Aeropantinum is the lantana recolor of a Quickshell desktop shell, made as an extra selectable Hyprland shell for the Ray{a}ero-Lantana edition 1.0. It wears the lantana palette: crimson red, orange, golden yellow, cream, rich leaf green, and burgundy shadow, with aqua gloss bubbles and sunray gloss over the whole shell.

## Gallery

| | |
|---|---|
| ![Login screen](docs/images/login.svg) | ![Boot splash](docs/images/splash.svg) |

![Default lantana wallpaper](docs/images/default-wallpaper.svg)

| ![Ray{a}ero-Lantana installed desktop](docs/images/desktop.svg) | ![Start menu](docs/images/start-menu.svg) |
| ![Aeropantinum session, lantana recolor](docs/images/aeropantinum-session.svg) | ![Fastfetch](docs/images/fastfetch.svg) |

## What it is

- A desktop shell built on Quickshell for Wayland compositors.
- Recolored end to end in the lantana palette, with aero gloss bubble styling.
- Packaged by Ray{a}ero-Lantana itself for its Ubuntu base, as an extra selectable Hyprland shell next to the edition's other desktops.
- The self-updater is disabled in the Ray{a}ero-Lantana edition, so an upstream update cannot overwrite the rebrand. Updates come with the edition.

## Supported compositors

Hyprland, Niri, Sway, Mango and Umbriel. In Ray{a}ero-Lantana, Aeropantinum is set up for Hyprland.

## Installation

In Ray{a}ero-Lantana 1.0, Aeropantinum is packaged with the edition as an extra selectable Hyprland session, Ray{a}ero Aeropantinum in the sign-in session picker. There is nothing extra to install, and the session is proven running in the edition.

Outside Ray{a}ero-Lantana, there is no Aeropantinum installer of its own yet. The upstream installer covers Arch, Fedora, Void, Gentoo and NixOS, and it installs the upstream shell, not this recolor. It does not cover Ubuntu, which is why the edition packages Aeropantinum itself.

## Running

To run the shell, launch `serpantinumd start`. The internal binary and path names still carry the upstream name where renaming them would risk breaking the shell; everything user-visible is Aeropantinum.

## Components kept from upstream

- The equalizer, balance, mono, channel swap, dynamic range modes and dynamic EQ run on [serpantinum-audio](https://github.com/ilyamiro/serpantinum-audio), a small PipeWire processor that replaces EasyEffects.
- The blue light filter and its day and night schedule run on [serpantinum-gamma](https://github.com/ilyamiro/serpantinum-gamma), a small Wayland daemon that replaces wl-gammarelay-rs.

## Upstream credit

Aeropantinum is a fork of [ilyamiro/serpantinum](https://github.com/ilyamiro/serpantinum) by Illia Miroshnichenko. All upstream work, and the shell this recolor stands on, is theirs. Upstream docs live at [serpantinum.dev](https://serpantinum.dev).

## License

Copyright (C) 2026 Illia Miroshnichenko

This project is licensed under the GNU Affero General Public License version 3, or (at your option) any later version. See the [LICENSE.md](LICENSE.md) file for the full license text.
