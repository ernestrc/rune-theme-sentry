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

Rune then asks whether to use the `sentry` color theme, showing it as soon as
you move to its button. Picking it sets `gui.default_theme: sentry` in your
config; removing the package puts your previous color theme back. You can
also switch to it at any time with `guithemecolors sentry`.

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
- `shaders/working-tab.kage` marks the tabs of programs at work, such as a
  terminal running a command, and of the workspaces that own them: the tab's
  face pulses from its own color to yellow. The outline, the label and the bar
  stay as they are. The terminal UI pulses the label yellow instead.
- `shaders/working-tab-outline.kage` marks them instead by pulsing the black
  outline round the tab, and the thicker base under it, to yellow.
- `assets/` contains only the PNGs referenced by the overlay. Versioned paths
  keep each surface tied to its artwork. The wallpaper shader and the icon use
  plain paths; sprite URIs and image sources in status layouts use `file://`.
  All paths are rooted at `$RUNE_DATADIR/lib/$RUNE_PKG_ID/`.

## Working tabs

The package plays `working-tab.kage` under `animations.active_content_tab` and
`animations.active_workspace_tab`, one pulse every `loop`. Its settings go
under `uniforms`:

- `Color`: what the face pulses to. The package sets the palette's
  `yellow`, `#dfca9f`; any color name or hex value works, such as
  `"#f5c542"` for a brighter yellow.
- `Low`: how much of `Color` the face keeps at the start of each pulse, up to
  `1`, which holds it steady. Unset, `0`: the face pulses all the way back to
  its own color.

The shader finds the face inside the tab's outline and changes only the
face's share of each pixel, so the label and the antialiased edges keep their
colors. It draws within the tab, so it needs no `outset`, and the package sets
it to `0`. To change the pulse, set the same keys in your own config, which
wins over the package's:

```yaml
animations:
  active_content_tab:
    loop: 1200ms
    uniforms:
      Color: "#f5c542"
      Low: 0.5
  active_workspace_tab:
    loop: 1200ms
    uniforms:
      Color: "#f5c542"
      Low: 0.5
```

To pulse the outline instead, set `shader` under both keys to
`$RUNE_DATADIR/lib/github.com/ernestrc/rune-theme-sentry/shaders/working-tab-outline.kage`.
It takes the same `Color` and `Low`, with `Low` the share of `Color` at the
darkest point of each pulse, where `0` is the outline's own black. The tab's
images are scaled to the tab, which leaves the outline's edges half across a
pixel, so it redraws the outline in the theme's tab shape in whole pixels
rather than tinting it. A `shader` of another package, such as a glow,
replaces the pulse altogether.

For the translucent notification progress shadow, use a Rune build that
preserves the pane behind the progress row (commit `3bc0d65d4` or later).
The package configures appearance, not extension binaries, key bindings,
sounds, or environment variables. Rune Agent is optional.

Not affiliated with or endorsed by Sentry.
