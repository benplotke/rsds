# (rsds) Reasonably Sane Display Settings

A high quality standalone display settings application for Linux.

![Screen shot of the TUI with 3 monitors](assets/screen-shot.png)

## Install

On Arch Linux, packages are available in the AUR for [Wayland](https://aur.archlinux.org/packages/rsds-w) and [X11](https://aur.archlinux.org/packages/rsds-x). For other distros, see [Building and Installing from Source](#building-and-installing-from-source)

## Requirements

### Wayland (`rsds-w`)
A wlroots-style compositor that implements `wlr-output-management`,
`wlr-gamma-control` and `wlr-layer-shell`, such as labwc, Sway, niri, river or
Wayfire. GNOME and KDE Plasma on Wayland do not implement these protocols and
are not supported.

### X11 (`rsds-x`)
Any window manager on an X server with RandR 1.3 or newer. Full desktop
environments (GNOME, KDE Plasma, Xfce) run their own display and power
daemons, which may undo or fight rsds's changes.

### Both
- D-Bus (`libdbus-1`)
- systemd-logind or elogind, for lid handling and brightness. Distros
  without systemd (Void, Artix, Gentoo with OpenRC, Alpine) work with elogind.
- Optional: `hwdata` (`/usr/share/hwdata/pnp.ids`). Without it, the X11 version
  names monitor makers by their 3-letter PNP ID, so saved profiles won't match
  between X11 and Wayland.

Only install one of `rsds-w` and `rsds-x`. Both provide binaries named `rsds`
and `rsds-daemon`.

The Wayland package was developed on Labwc and the X11 package was developed on OpenBox. If you have compatibility issues, feel free to raise an issue.

## Building and Installing from Source

### Dependencies

rsds needs Rust 1.88 or newer. If your distro's `rustc` is older (e.g. Debian
stable, Ubuntu LTS), install a current toolchain with [rustup](https://rustup.rs).

Install the dependencies, including build dependencies:

| Distro        | Command                                                                              |
|---------------|--------------------------------------------------------------------------------------|
| Arch          | `sudo pacman -S --needed cargo gcc pkgconf dbus hwdata`                              |
| Debian/Ubuntu | `sudo apt install build-essential pkg-config libdbus-1-dev hwdata` (Rust via rustup) |
| Fedora        | `sudo dnf install cargo gcc pkgconf dbus-devel hwdata`                               |
| openSUSE      | `sudo zypper install cargo gcc pkg-config dbus-1-devel hwdata`                       |
| Void          | `sudo xbps-install cargo gcc pkg-config dbus-devel elogind hwids`                    |
| Alpine        | `sudo apk add cargo gcc musl-dev pkgconf dbus-dev libgcc elogind hwdata-pnp`         |

### Build and Install

Clone the repo:

```
git clone https://github.com/benplotke/rsds.git && cd rsds.
```

Build for Wayland:

```
cargo build --locked --release -p rsds-w
```
Build for X11:

```
cargo build --locked --release -p rsds-x    # X11
```

Then, copy the binaries:

```
sudo install -Dm755 -t /usr/local/bin target/release/rsds target/release/rsds-daemon
```

### Development Build and Run

For development, you can start the daemon with
`cargo run --release -p rsds-w --bin rsds-daemon` and start the UI with `cargo run --release -p rsds-w --bin rsds`.

## Starting the Daemon on Login

Start `rsds-daemon` once per session with your compositor or window manager.

| Setup          | Where                                   | Line                                 |
|----------------|-----------------------------------------|--------------------------------------|
| labwc          | `~/.config/labwc/autostart`             | `rsds-daemon &`                      |
| Sway           | `~/.config/sway/config`                 | `exec rsds-daemon`                   |
| Hyprland       | `~/.config/hypr/hyprland.conf`          | `exec-once = rsds-daemon`            |
| niri           | `~/.config/niri/config.kdl`             | `spawn-at-startup "rsds-daemon"`     |
| river          | `~/.config/river/init`                  | `rsds-daemon &`                      |
| Openbox        | `~/.config/openbox/autostart`           | `rsds-daemon &`                      |
| startx         | `~/.xinitrc` (before the `exec` line)   | `rsds-daemon &`                      |

Desktop environments that follow the XDG autostart spec also pick up a file
`~/.config/autostart/rsds-daemon.desktop`:

```
[Desktop Entry]
Type=Application
Name=rsds daemon
Exec=rsds-daemon
```

## Goals
This project aims to provide a high quality standalone manager for configuration of monitors. This includes sane defaults for newly plugged in monitors, automatic restoration of configuration when plugging into previously seen monitors, and an intuitive UI for configuring monitors. The feature set and experience are inspired by Windows 11's Display Settings, though it improves on it in many ways. The UI is inspired by btop.

## Philosophy
Computers should do what we want, and no more. Programs should do what they do with as little resources as possible. What a program does should be done well.

## Issues With Existing Solutions
- lxrandr – does not support advanced features like arbitrary screen positioning
- xlayoutdisplay - does not support advanced features like arbitrary screen positioning
- arandr + autorandr – despite the name, you have to run CLI commands to save a configuration
- wdisplays + kanshi – This is very close to what I want. I think mine is nicer though
- way-displays – does not support advanced features like arbitrary screen positioning

## Design Choices
- Rust for the combination of performance and safety
- Ratatui for esthetics and small binary size
- An X11 version and a Wayland version to keep the binary size down for each
- JSON for saved configurations so the internal state of the program can be serialized in a readable format.

## UI Features
- Graphical view of the monitors which can be dragged with the mouse to rearrange
- Graphical view has automatic snapping
- Monitors can be dragged on top of each other to duplicate
- All available monitors are visible in the UI, but disabled ones are grayed out
- Brightness slider for the built-in display, on laptops only
- Nightlight toggle with optional schedule
- Identify button which causes each screen to flash its number
- List of monitors with the settings for each
- Settings for each monitor are: on or off, primary (X11 only), resolution, refresh rate, orientation, scale, and duplicate (to duplicate other monitors).
- New layout reverts after 15 seconds if you don't select "keep" on the countdown
- If you duplicate another display or turn off a display, then revert that change, the screen jumps back to its previous position if the layout has otherwise not changed.
- Lid close options to either suspend, suspend if not docked, never suspend, or use the system defaults

## Daemon Features
- Settings for previously configured monitor sets are saved as JSON to ~/.config/rsds/profiles.json
- When you plug in a new monitor, the monitor is added to the right of your existing monitors. The existing screens continue to have their present size and windows.
- When monitors are added or removed, if the current set of monitors has settings, those settings are applied

## Lid Close Options
Because we need to handle the common desired behavior around closing the lid while docked, we added full control of the lid behavior, even though there is some overlap with other systems.
1. Always suspend on lid close - closing the lid suspends, even if external monitors are attached.
2. Suspend unless docked - closing the lid while external monitors are attached does not suspend the computer; rather reconfigures to just the external monitors
3. Never suspend - if not docked, turn off the display, else, perform like option 2.
4. System default - do not influence suspend, but do reconfigure displays if needed

## Troubleshooting

### Laptop Suspends on Lid Close

rsds can only override logind's lid handling. Check for anything else that
suspends when the lid closes:

- **acpid:** if `acpid` is running, make sure its lid event doesn't suspend.
  On Arch this is the lid case in `/etc/acpi/handler.sh`; on Debian-based
  distros, look in `/etc/acpi/events/`.
- **Desktop power managers:** xfce4-power-manager, GNOME Settings Daemon
  and KDE PowerDevil handle the lid themselves. Turn off their lid action.
- **logind settings:** the `HandleLidSwitch*` settings apply only when the lid
  close option is *System default*. They can be set in `/etc/systemd/logind.conf`,
  in drop-ins under `/etc/systemd/logind.conf.d/`, or in
  `/etc/elogind/logind.conf` on elogind systems.
