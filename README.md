# Rimokon: Omarchy bar remote for your TV

![The Rimokon panel](preview.png)

The Omarchy bar widget from [Rimokon](https://github.com/eyadsibai/rimokon):
TV power and volume, the TV as a wireless screen, and media keys, for LG webOS, Samsung
Tizen, Android/Google and DLNA TVs, and the way into Rimokon's full remote (a touchpad and
typing) and its caster. Those two windows are Rimokon's own Linux app, which comes with
Rimokon and runs on Quickshell, as Omarchy's shell does.

## Dependencies

The widget drives `rimokon` and keeps the compatible `beam` command. Install the two in either order:

- **Rimokon first:** install it, then run `rimokon setup`. It sets up your TV and, on Omarchy,
  offers to put this widget on the bar (it asks first).
- **The widget first:** add it (below). Until `rimokon` is there, its panel shows
  **Install Rimokon**, which opens a terminal running `yay -S --needed rimokon-bin` (or paru;
  Nix or Homebrew off Arch);
  then **Set up your TV** runs `rimokon setup`.

```sh
yay -S rimokon-bin        # Arch / Omarchy (AUR); Homebrew and Nix work too
rimokon setup
```

Other ways to install are in Rimokon's [install steps](https://github.com/eyadsibai/rimokon#install).
Optional extras, such as Moonlight for the TV as a screen or soco-cli for a Sonos, are listed
in the same place.

## Install

```sh
omarchy plugin add https://github.com/eyadsibai/omarchy-rimokon-plugin --enable
```

Upgrading the old widget? After updating Rimokon, run `rimokon --widget-migrate`
instead. It installs the new widget and keeps the old widget’s bar position and
settings. If both widgets have custom settings or positions, disable the one
you do not want before migrating. Old `omarchy-shell eyad.beam` shortcuts still work.

See the [v0.12 design preview](https://github.com/eyadsibai/rimokon/blob/main/docs/design/remote-controls.md)
for the planned panel, Remote and Cast. The usage below describes the current plugin.

## Usage

- Click the TV icon for the panel: power, volume, TVs, the TV as a screen, and the remote.
- Scroll on the icon for volume, middle-click to mute, right-click to refresh.
- Press Enter in the panel for the remote: touchpad, keys, typing, app buttons and casting
  (it runs `rimokon remote --window`; bind that to a key to open the remote without the panel).
- The widget's settings (title, refresh interval, hide when away, media keys) are in
  Omarchy's bar settings.

## Remove

```sh
omarchy plugin remove eyad.rimokon
```

That disables the widget and deletes its folder. The remote keeps one small file, its
touchpad speed (older versions of this widget kept it in `eyad-beam-remote.json`); delete
them too if you like:

```sh
rm -f "${XDG_STATE_HOME:-$HOME/.local/state}/rimokon/remote.json" "${XDG_STATE_HOME:-$HOME/.local/state}/beam/remote.json" "${XDG_STATE_HOME:-$HOME/.local/state}/eyad-beam-remote.json"
```

Rimokon itself stays until you uninstall the package (`yay -R rimokon-bin`, or `yay -Rs beam-tv-bin`
if you had Beam before and still have that package; see Rimokon's README for the other installs).
Uninstalling keeps the settings in `~/.config/rimokon` or the existing `~/.config/beam`. Delete
the settings folder you actually use only if you also want to remove your saved devices and pairing keys.

The widget changes your settings only when you ask it to: picking a TV changes only the panel; **Make default**
makes it your default TV (the same as `rimokon use`), and `rimokon setup` runs only when you click Set up.

Links, paths and searches you paste into the remote or the cast window reach `rimokon` and
`cast` on stdin, not in their command-line arguments. Child programs such as `ffprobe`
and `ffmpeg` may still show local file paths in the process list.

## License and issues

MIT, see [LICENSE](LICENSE). This repo is a copy made automatically from each Rimokon
release, so the widget matches the `rimokon` that release ships; send issues
and pull requests [there](https://github.com/eyadsibai/rimokon/issues).
