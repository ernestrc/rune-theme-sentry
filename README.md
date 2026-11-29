# Sentry-inspired theme for Rune

Dark plum panes with black outlines, a subtle change in brightness on focus,
and the Star Drift wallpaper, a shader that redraws its nebula, wave lines and
stars to fit any window. The focused chat input and selected inbox
card share the same `#322e3e` fill. The package name is `rune-theme-sentry`;
the palette name inside Rune is `sentry`.

![Star Drift rendered at 1600×900: a dark dust lane cuts through a violet nebula beneath a bright blue-white star](docs/star-drift-preview.jpg)

The preview is an offscreen render of the shader, not an input texture. Visual
references: the starlight in [Kali’s *Star Nest*](https://www.shadertoy.com/view/XlfGRj)
and the layers of light and shadow in [iq’s *Clouds*](https://www.shadertoy.com/view/XslGRr).
For the surrounding Rune UI, see the [earlier theme screenshot](docs/violet-ledger.png).

## Install and select

Once this repository is published, run in the Rune console:

```
pkg install github.com/ernestrc/rune-theme-sentry
```

Reload Rune, then use `guitheme sentry`. For startup, set this in your
own config (the package does not change your default palette):

```yaml
gui:
  default_theme: sentry
```

Rune merges the package config without replacing existing user values. If a
surface retains its old style, check for a local override. In particular, the
quick menu is one ordered list: a custom `gui.quick_menu` takes precedence
over this package's standard 17-button menu.

## Package contents

- `config.yaml` styles browser and workspace tabs, tiled and floating frames,
  scroll bars, prompts, the app icon, and the editor status bar. It also styles
  the Rune Agent input and status bar, program-status inbox and notifications.
- `shaders/star-drift.kage` draws the wallpaper on the GPU, sized from each
  window, over the pane color: `#211d2b`, or `#262230` on focus. It is a
  still, so it costs nothing once drawn. The terminal UI, which cannot run
  shaders, shows Rune's default wallpaper.
- `assets/` contains only the PNGs referenced by the overlay. Versioned paths
  keep each surface tied to its artwork. The wallpaper shader and the icon use
  plain paths; sprite URIs and image sources in status layouts use `file://`.
  All paths are rooted at `$RUNE_DATADIR/lib/$RUNE_PKG_ID/`.

For the translucent notification progress shadow, use a Rune build that
preserves the pane behind the progress row (commit `3bc0d65d4` or later).
The package configures appearance, not extension binaries, key bindings,
sounds, or environment variables. Rune Agent is optional.

Not affiliated with or endorsed by Sentry.
