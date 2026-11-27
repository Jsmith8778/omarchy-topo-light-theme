# Topo Light

A light Omarchy / Hyprland theme inspired by topographic contour maps. Warm off-white paper, near-black text, and coloured terminal signals keep the desktop readable. Three original 3840 × 2160 wallpapers trace ridges, peaks, and a basin.

![Topo Light desktop mock](preview.png)

## Install

```sh
omarchy-theme-install https://github.com/Jsmith8778/omarchy-topo-light-theme
```

Omarchy derives the theme name **topo-light** from the repository name. The default wallpaper is `1-topo-light-ridge.png`; a saved selection or custom background can take precedence. The separate [topo theme](https://github.com/Jsmith8778/omarchy-topo-theme) contains the other variant.

## Palette

![Topo Light palette](previews/palette.png)

`mode = "light"`. The surface roles follow bundled `white`, `flexoki-light`, and `catppuccin-latte` (`themes/<name>/colors.toml:7-10`): `dark_background`, `darker_background`, and even `lighter_background` are darker than the paper background. Bright ANSI entries are deeper, darker emphasis colours to preserve light-theme readability. Red, green, and cyan carry clearer chroma; yellow, blue, and magenta retain muted but distinct hues. ANSI 0 is the background and ANSI 8 is readable `muted` text.

| Key | Hex |
| --- | --- |
| `accent` | `#303030` |
| `selection` | `#d8d7d3` |
| `muted` | `#5c5c5c` |
| `selection_foreground` | `#202020` |
| `selection_background` | `#d8d7d3` |
| `background` | `#ecebe8` |
| `dark_background` | `#e0dfdc` |
| `darker_background` | `#d4d3d0` |
| `lighter_background` | `#dcdad6` |
| `foreground` | `#222222` |
| `dark_foreground` | `#646464` |
| `light_foreground` | `#383838` |
| `bright_foreground` | `#161616` |
| `red` | `#943b35` |
| `yellow` | `#776027` |
| `orange` | `#8f5c2c` |
| `green` | `#3e7135` |
| `cyan` | `#006970` |
| `blue` | `#4b5e82` |
| `magenta` | `#795477` |
| `brown` | `#624c3b` |
| `bright_red` | `#742c27` |
| `bright_yellow` | `#594615` |
| `bright_green` | `#2f5929` |
| `bright_cyan` | `#004f58` |
| `bright_blue` | `#344567` |
| `bright_magenta` | `#5d3b5c` |
| `hyprland_inactive_border` | `#7e7e7e` |

## Contrast and colour separation

Upstream's look check requires **foreground at least 7:1**, and **accent, dark_foreground, red, green, yellow, and blue at least 3:1** against background (`bin/omarchy-agent-look-theme:68`). It also requires foreground on selection at least 4.5:1 (`:73-74`). We enforce **4.5:1 on every ANSI 1–15**, foreground and muted; foreground also meets upstream's stricter 7:1 bar. Explicit selection foreground, ordinary foreground, and muted all meet 4.5:1 on selection. ANSI 0 intentionally equals background and is exempt. The retained inactive border meets 3:1.

All rows below pass. Ratios use WCAG sRGB relative luminance; the validator checks the actual mappings returned by upstream's colour resolver.

| Role | Colour | Background | Contrast | Minimum |
| --- | --- | --- | ---: | ---: |
| fg | `#222222` | `#ecebe8` | 13.35:1 | 7:1 |
| muted | `#5c5c5c` | `#ecebe8` | 5.61:1 | 4.5:1 |
| accent | `#303030` | `#ecebe8` | 11.07:1 | 3:1 |
| dark_foreground | `#646464` | `#ecebe8` | 4.96:1 | 3:1 |
| selection pair | `#202020` | `#d8d7d3` | 11.31:1 | 4.5:1 |
| foreground on selection | `#222222` | `#d8d7d3` | 11.05:1 | 4.5:1 |
| muted on selection | `#5c5c5c` | `#d8d7d3` | 4.64:1 | 4.5:1 |
| inactive border | `#7e7e7e` | `#ecebe8` | 3.41:1 | 3:1 |
| ANSI 1 (red) | `#943b35` | `#ecebe8` | 6.00:1 | 4.5:1 |
| ANSI 2 (green) | `#3e7135` | `#ecebe8` | 4.87:1 | 4.5:1 |
| ANSI 3 (yellow) | `#776027` | `#ecebe8` | 5.05:1 | 4.5:1 |
| ANSI 4 (blue) | `#4b5e82` | `#ecebe8` | 5.47:1 | 4.5:1 |
| ANSI 5 (magenta) | `#795477` | `#ecebe8` | 5.26:1 | 4.5:1 |
| ANSI 6 (cyan) | `#006970` | `#ecebe8` | 5.41:1 | 4.5:1 |
| ANSI 7 (foreground) | `#222222` | `#ecebe8` | 13.35:1 | 4.5:1 |
| ANSI 8 (muted) | `#5c5c5c` | `#ecebe8` | 5.61:1 | 4.5:1 |
| ANSI 9 (bright_red) | `#742c27` | `#ecebe8` | 8.26:1 | 4.5:1 |
| ANSI 10 (bright_green) | `#2f5929` | `#ecebe8` | 6.82:1 | 4.5:1 |
| ANSI 11 (bright_yellow) | `#594615` | `#ecebe8` | 7.62:1 | 4.5:1 |
| ANSI 12 (bright_blue) | `#344567` | `#ecebe8` | 8.03:1 | 4.5:1 |
| ANSI 13 (bright_magenta) | `#5d3b5c` | `#ecebe8` | 7.84:1 | 4.5:1 |
| ANSI 14 (bright_cyan) | `#004f58` | `#ecebe8` | 7.80:1 | 4.5:1 |
| ANSI 15 (bright_foreground) | `#161616` | `#ecebe8` | 15.18:1 | 4.5:1 |

CIELAB uses sRGB, D65 and the 2° observer; C* is chroma and L* is lightness. Both normal and bright red/green must have C* ≥25, cyan C* ≥20. Green is brighter than red by at least 1.3× in relative luminance, without the WCAG +0.05 offset. ΔE76 values are descriptive, not a guarantee of colour-vision accessibility; luminance provides another distinguishing cue.

| Role | Hex | L* | C* | Minimum C* |
| --- | --- | ---: | ---: | ---: |
| red | `#943b35` | 37.27 | 43.53 | 25 |
| green | `#3e7135` | 42.90 | 40.94 | 25 |
| cyan | `#006970` | 40.03 | 25.28 | 20 |
| bright_red | `#742c27` | 28.54 | 36.89 | 25 |
| bright_green | `#2f5929` | 33.79 | 34.44 | 25 |
| bright_cyan | `#004f58` | 30.15 | 20.63 | 20 |
| yellow | `#776027` | 41.90 | 35.25 | — |
| bright_yellow | `#594615` | 30.78 | 31.39 | — |
| blue | `#4b5e82` | 39.77 | 22.58 | — |
| bright_blue | `#344567` | 29.32 | 22.29 | — |
| magenta | `#795477` | 40.80 | 25.64 | — |
| bright_magenta | `#5d3b5c` | 29.98 | 25.03 | — |
| orange | `#8f5c2c` | 43.77 | 39.00 | — |
| brown | `#624c3b` | 34.15 | 15.19 | — |

| Pair | Green / red relative luminance | Minimum |
| --- | ---: | ---: |
| normal | 1.352 | 1.3 |
| bright | 1.397 | 1.3 |

| Pair | ΔE76 |
| --- | ---: |
| red / bright_red | 10.97 |
| green / bright_green | 11.20 |
| yellow / bright_yellow | 11.77 |
| blue / bright_blue | 10.49 |
| magenta / bright_magenta | 10.83 |
| cyan / bright_cyan | 11.25 |
| orange / brown | 25.68 |

## Wallpapers

All PNGs are **3840 × 2160**, below 5 MB each. Matching vector sources live in `src/`; JPEG thumbnails and the palette preview are **960 × 540**. Sizes are exact bytes after regeneration.

| Wallpaper | PNG bytes | SVG bytes | JPEG bytes |
| --- | ---: | ---: | ---: |
| [![1-topo-light-ridge](previews/1-topo-light-ridge.jpg)](backgrounds/1-topo-light-ridge.png) **1-topo-light-ridge** | 560,695 | 106,460 | 95,843 |
| [![2-topo-light-peaks](previews/2-topo-light-peaks.jpg)](backgrounds/2-topo-light-peaks.png) **2-topo-light-peaks** | 733,132 | 165,663 | 102,548 |
| [![3-topo-light-basin](previews/3-topo-light-basin.jpg)](backgrounds/3-topo-light-basin.png) **3-topo-light-basin** | 518,627 | 98,646 | 90,775 |

## Generate

Python 3.11+ with NumPy and Pillow already available is sufficient. No artwork download is needed.

```sh
python3 tools/generate_wallpapers.py
python3 tools/generate_previews.py
```

The wallpaper generator builds a complete scalar field from rotated Gaussian hills and four octaves of quintic-interpolated value noise. Marching squares, an asymptotic saddle decider, shared edge IDs, Ramer–Douglas–Peucker simplification and two Chaikin passes produce smooth original polylines. The same one-decimal coordinates feed SVG paths and a 2× Pillow render, downsampled with Lanczos. Every fifth contour is an index line: 1 px minor / 2 px index at final resolution, using `#b1b0ae` / `#858482` on `#ecebe8`. An exact 256-entry colour ramp preserves the warm paper without dithering.

| Terrain | Fixed seed | Elevation levels |
| --- | ---: | ---: |
| ridge | 2704 | 47 |
| peaks | 2705 | 56 |
| basin | 2706 | 50 |

Only this repository's three designs are generated. The light terrain retains the original mirrored/offset Gaussian parameters and seeds from the former wallpapers 4–6. Regenerated wallpaper PNGs match their original bytes. SVG geometry is unchanged; the namespace is now the plain `http://www.w3.org/2000/svg` URL. Use `--only 1-topo-light-ridge` to regenerate one design.

Previews use system fonts resolved through `fc-match`, falling back to Pillow's default font. Font files are not bundled; text can change with the system font and Pillow versions. The desktop (**2560 × 1440**) and unlock (**1920 × 1080**) previews are illustrative Pillow mockups with synthetic text. `unlock.png` is **800 × 188 RGBA**, with a dark-grey contour emblem and wordmark. Plymouth copies this logo unchanged and uses separate solid background/text colours (`bin/omarchy-plymouth-set:274`, `:281-292`); the wallpaper in the unlock mock is for presentation.

## Validate

The recorded upstream commit is **`cbd7139ac67b8ef421cf828507ac6f59e02c7c9b`**. For a fresh checkout:

```sh
git clone https://github.com/basecamp/omarchy.git ../omarchy
git -C ../omarchy checkout cbd7139ac67b8ef421cf828507ac6f59e02c7c9b
python3 tools/validate.py --upstream ../omarchy
```

Validation runs offline against that checkout. It inventories bundled files, parses the installed-theme deny list, checks palette/config syntax, resolves colours through upstream, checks contrast/chroma, image dimensions, source pairs and public-file privacy, then runs the unmodified upstream look checker. The inventory is an observation of bundled files, not an installation allowlist.

If real `magick` is on PATH it is used. Otherwise the validator prepends `tools/magick_shim`, whose Pillow implementation supports only the look checker's image statistics and first-background crop. Its rendered output omits the drawing/annotation operations; it is not an ImageMagick desktop-render equivalence test. The current run used **the Pillow shim**, with upstream exit 0 and `problems: none`.

```text
PASS topo-light validation: 43 checks passed, 0 failed.
Upstream look: exit 0; backgrounds: 3; problems: none
Image statistics/render backend: tools/magick_shim/magick (Pillow)
```

[Fresh output, wallpaper sizes and validation limits](VALIDATION.md) record the result. Public-file scanning covers filenames, text, Python comments/string literals, and decoded image metadata. It excludes git/environment/cache metadata and recognizes ordinary file suffixes. The only URL exceptions are exactly the W3C SVG namespace and, in Markdown docs, GitHub URLs under `Jsmith8778` or `basecamp/omarchy`. Other email/hostname-like text and absolute machine paths are rejected. This pattern scan is a sanity check, not a proof about arbitrary data or historical commits.

## Upstream compatibility

The semantic `colors.toml` format drives Omarchy's generated application configs. No legacy `light.mode`, application configs or Lua files are shipped. Git-installed themes exclude top-level Lua files and `INSTALLED_THEME_DENIED` entries (`bin/omarchy-theme-set:36`, `:276-286`). `chromium.theme` is `236,235,232`, matching the background.

`icon_mark` is omitted so `bin/omarchy-theme-icon-palette:186-193` derives it. The unused `active_border_color` and `active_tab_background` keys and redundant `hyprland_active_border` override are absent. `hyprland_inactive_border` is retained because `default/themed/hyprland.lua.tpl:2` consumes it for the borders at `:8` and `:15`.

### Installed size

At the pinned commit, `bin/omarchy-theme-set:354` says `for entry in "$source"/*; do`; `:358` skips symlinks and denied top-level names; `:363-364` recurses with `stage_installed_dir "$entry" "$NEXT_THEME_PATH/$name"`; and `:366` copies files with `cp "$entry" "$NEXT_THEME_PATH/$name"`. The helper at `:325-332` recursively copies non-hidden entries, skipping symlinks. There is no configurable ignore list or installation allowlist; the shell glob excludes dotfiles. Documentation is copied too.

`previews/`, `src/`, and `tools/` are intentionally retained as regular files and are copied on **each theme switch**: approximately **0.77 MB** combined (766,505 bytes; previews 334,909, sources 370,769, tools 60,827; decimal MB, generated caches excluded).

## License

[MIT](LICENSE). Copyright (c) 2026 Jsmith8778. Wallpapers, vector sources, contour artwork, mockups, scripts and palette are original procedural work. No existing artwork was copied.
