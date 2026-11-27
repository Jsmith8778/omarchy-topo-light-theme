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
| `muted` | `#565656` |
| `selection_foreground` | `#202020` |
| `selection_background` | `#d8d7d3` |
| `background` | `#ecebe8` |
| `dark_background` | `#e0dfdc` |
| `darker_background` | `#d4d3d0` |
| `lighter_background` | `#dcdad6` |
| `foreground` | `#222222` |
| `dark_foreground` | `#5b5b5b` |
| `light_foreground` | `#383838` |
| `bright_foreground` | `#161616` |
| `red` | `#641611` |
| `yellow` | `#6b591a` |
| `orange` | `#805020` |
| `green` | `#36652e` |
| `cyan` | `#00656c` |
| `blue` | `#405177` |
| `magenta` | `#734f71` |
| `brown` | `#624c3b` |
| `bright_red` | `#4c0b08` |
| `bright_yellow` | `#594615` |
| `bright_green` | `#2f5929` |
| `bright_cyan` | `#004f58` |
| `bright_blue` | `#2c3a5e` |
| `bright_magenta` | `#5d3b5c` |
| `hyprland_inactive_border` | `#7e7e7e` |

## Contrast and colour separation

Upstream's look check requires foreground at least 7:1 and accent, dark_foreground, red, green, yellow and blue at least 3:1 against background (`bin/omarchy-agent-look-theme:68`); foreground on selection must reach 4.5:1 (`:73-74`). This theme enforces **all ANSI 1–15 at least 4.5:1 on background**, and **all six normal accents, their six bright variants, muted, dark_foreground, orange, accent, light_foreground, selection_foreground and purple at least 4.5:1 on every surface and selection**. Foreground on selection and selection_foreground on selection_background both exceed **7:1**. ANSI 0 intentionally equals background and is exempt; the inactive border meets 3:1.

All rows below pass. Ratios use WCAG sRGB relative luminance and actual mappings from upstream's `omarchy-theme-color --all` resolver.

| Role | Colour | Background | Contrast | Minimum |
| --- | --- | --- | --- | --- |
| fg | `#222222` | `#ecebe8` | 13.35:1 | 7:1 |
| muted | `#565656` | `#ecebe8` | 6.16:1 | 4.5:1 |
| accent | `#303030` | `#ecebe8` | 11.07:1 | 4.5:1 |
| orange | `#805020` | `#ecebe8` | 5.71:1 | 4.5:1 |
| dark_foreground | `#5b5b5b` | `#ecebe8` | 5.70:1 | 4.5:1 |
| selection pair | `#202020` | `#d8d7d3` | 11.31:1 | 7:1 |
| foreground on selection | `#222222` | `#d8d7d3` | 11.05:1 | 7:1 |
| muted on selection | `#565656` | `#d8d7d3` | 5.10:1 | 4.5:1 |
| inactive border | `#7e7e7e` | `#ecebe8` | 3.41:1 | 3:1 |
| ANSI 1 (red) | `#641611` | `#ecebe8` | 10.58:1 | 4.5:1 |
| ANSI 2 (green) | `#36652e` | `#ecebe8` | 5.76:1 | 4.5:1 |
| ANSI 3 (yellow) | `#6b591a` | `#ecebe8` | 5.74:1 | 4.5:1 |
| ANSI 4 (blue) | `#405177` | `#ecebe8` | 6.62:1 | 4.5:1 |
| ANSI 5 (magenta) | `#734f71` | `#ecebe8` | 5.71:1 | 4.5:1 |
| ANSI 6 (cyan) | `#00656c` | `#ecebe8` | 5.72:1 | 4.5:1 |
| ANSI 7 (foreground) | `#222222` | `#ecebe8` | 13.35:1 | 4.5:1 |
| ANSI 8 (muted) | `#565656` | `#ecebe8` | 6.16:1 | 4.5:1 |
| ANSI 9 (bright_red) | `#4c0b08` | `#ecebe8` | 12.96:1 | 4.5:1 |
| ANSI 10 (bright_green) | `#2f5929` | `#ecebe8` | 6.82:1 | 4.5:1 |
| ANSI 11 (bright_yellow) | `#594615` | `#ecebe8` | 7.62:1 | 4.5:1 |
| ANSI 12 (bright_blue) | `#2c3a5e` | `#ecebe8` | 9.40:1 | 4.5:1 |
| ANSI 13 (bright_magenta) | `#5d3b5c` | `#ecebe8` | 7.84:1 | 4.5:1 |
| ANSI 14 (bright_cyan) | `#004f58` | `#ecebe8` | 7.80:1 | 4.5:1 |
| ANSI 15 (bright_foreground) | `#161616` | `#ecebe8` | 15.18:1 | 4.5:1 |

### Surface matrix summary

All **114 combinations** (19 roles × 6 named surfaces, including both selection aliases) pass. The full matrix and template-role audit are in [VALIDATION.md](VALIDATION.md). Added roles are orange (syntax text), accent (highlighted text), light_foreground (graph/process text), selection_foreground (selected text), and purple (foot's explicit magenta alias). Brown is only passed into Neovim's palette in the supplied templates, with no explicit text assignment; unused aliases, cursor fills and graphical/background roles are excluded. No surface colour changed; the paper ordering is preserved. The limiting role on every surface is dark_foreground, with a global minimum of **4.536:1** on darker_background.

| Surface | Hex | Minimum across 19 roles | Limiting role |
| --- | --- | --- | --- |
| `background` | `#ecebe8` | 5.70:1 | `dark_foreground` |
| `dark_background` | `#e0dfdc` | 5.10:1 | `dark_foreground` |
| `darker_background` | `#d4d3d0` | 4.54:1 | `dark_foreground` |
| `lighter_background` | `#dcdad6` | 4.86:1 | `dark_foreground` |
| `selection` | `#d8d7d3` | 4.72:1 | `dark_foreground` |
| `selection_background` | `#d8d7d3` | 4.72:1 | `dark_foreground` |

Orange changed from `#8f5c2c` to `#805020`; all other colours are unchanged. Its resolved contrast is **5.708:1** on background, **5.106:1** on dark_background, **4.545:1** on darker_background, **4.874:1** on lighter_background, and **4.725:1** on both selection aliases.

### Chroma and hue identities

CIELAB uses sRGB, D65 and the 2° observer; C* is chroma and L* is lightness. Normal and bright red/green must have C* ≥25; normal and bright cyan must have C* ≥20. Warm red, green, ochre yellow, orange, teal cyan, blue and magenta remain distinct. Bright entries are darker emphasis tones.

| Role | Hex | L* | C* | Minimum C* |
| --- | --- | --- | --- | --- |
| red | `#641611` | 21.30 | 41.98 | 25 |
| green | `#36652e` | 38.36 | 38.29 | 25 |
| cyan | `#00656c` | 38.53 | 24.58 | 20 |
| bright_red | `#4c0b08` | 14.37 | 35.14 | 25 |
| bright_green | `#2f5929` | 33.79 | 34.44 | 25 |
| bright_cyan | `#004f58` | 30.15 | 20.63 | 20 |
| yellow | `#6b591a` | 38.46 | 37.38 | — |
| bright_yellow | `#594615` | 30.78 | 31.39 | — |
| blue | `#405177` | 34.61 | 24.14 | — |
| bright_blue | `#2c3a5e` | 24.86 | 23.93 | — |
| magenta | `#734f71` | 38.60 | 25.15 | — |
| bright_magenta | `#5d3b5c` | 29.98 | 25.03 | — |
| orange | `#805020` | 38.61 | 38.81 | 30 |
| brown | `#624c3b` | 34.15 | 15.19 | — |

The normal/bright pairs remain distinguishable; green is the closest pair (ΔE2000 4.08, a 1.301× luminance gap). Cyan is lighter than blue by **1.251×**, and bright_cyan is lighter than bright_blue by **1.441×**. These ordinary-vision differences are descriptive diagnostics. Orange is checked separately for **C* ≥30**, **CIELCh hue 50–70°** (actual **66.162°**) and **ΔE2000 ≥10** from each neighbouring warm colour:

| Orange versus | ΔE2000 |
| --- | ---: |
| red | 20.519 |
| bright_red | 23.963 |
| yellow | 12.039 |
| bright_yellow | 11.701 |
| brown | 11.380 |

| Pair | ΔE76 | ΔE2000 | Lighter/darker Y ratio |
| --- | --- | --- | --- |
| red / bright_red | 9.91 | 5.46 | 1.853 |
| green / bright_green | 5.98 | 4.08 | 1.301 |
| yellow / bright_yellow | 10.06 | 7.00 | 1.577 |
| blue / bright_blue | 9.85 | 7.66 | 1.901 |
| magenta / bright_magenta | 8.63 | 7.03 | 1.675 |
| cyan / bright_cyan | 9.60 | 7.44 | 1.650 |
| orange / brown | 24.05 | 11.38 | 1.291 |
| yellow / orange | 15.88 | 12.04 | 1.008 |
| cyan / blue | 29.51 | 21.30 | 1.251 |
| bright_cyan / bright_blue | 26.45 | 20.51 | 1.441 |

### Deuteranopia

The validator implements **Machado, Oliveira and Fernandes (2009), severity 1.0**, and **Viénot, Brettel and Mollon (1999)**. The latter is the single-plane simplification of the Brettel dichromat model: a Smith–Pokorny LMS projection along the missing M-cone axis onto the black/blue/yellow plane, adapted to linear sRGB. It is distinct from Brettel's full two-plane model.

Both simulations decode sRGB to linear RGB before projection, clip the simulated display gamut to [0,1], then compute D65 CIELAB and CIEDE2000 without 8-bit requantization. Every pair must reach **ΔE2000 ≥10 under both models**, plus **lighter/darker relative luminance ≥1.6** for the original and both simulated pairs. These luminance ratios use Y directly, without the WCAG +0.05 offset. Green is the lighter colour in every case. Simulation thresholds are useful checks, not a guarantee for every viewer or display.

| Pair | Simulation | ΔE2000 ≥10 | Original Y ratio ≥1.6 | Simulated Y ratio ≥1.6 | Result |
| --- | --- | --- | --- | --- | --- |
| normal | Machado 2009 | 10.723 | 3.096 | 2.402 | PASS |
| normal | Viénot 1999 | 10.831 | 3.096 | 2.433 | PASS |
| bright | Machado 2009 | 11.954 | 4.410 | 3.378 | PASS |
| bright | Viénot 1999 | 12.001 | 4.410 | 3.426 | PASS |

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

Validation runs offline against that checkout. It inventories bundled files, parses the installed-theme deny list, checks palette/config syntax, resolves colours through upstream, checks the full surface contrast matrix, chroma, orange hue/separation and both deuteranopia models, image dimensions, source pairs and public-file privacy, then runs the unmodified upstream look checker. The inventory is an observation of bundled files, not an installation allowlist.

If real `magick` is on PATH it is used. Otherwise the validator prepends `tools/magick_shim`, whose Pillow implementation supports only the look checker's image statistics and first-background crop. Its rendered output omits the drawing/annotation operations; it is not an ImageMagick desktop-render equivalence test. The current run used **the Pillow shim**, with upstream exit 0 and `problems: none`.

```text
PASS topo-light validation: 45 checks passed, 0 failed.
Upstream look: exit 0; backgrounds: 3; problems: none
Image statistics/render backend: tools/magick_shim/magick (Pillow)
```

[Fresh output, wallpaper sizes and validation limits](VALIDATION.md) record the result. Public-file scanning covers filenames, text, Python comments/string literals, and decoded image metadata. It excludes git/environment/cache metadata and recognizes ordinary file suffixes. The only URL exceptions are exactly the W3C SVG namespace and, in Markdown docs, GitHub URLs under `Jsmith8778` or `basecamp/omarchy`. Other email/hostname-like text and absolute machine paths are rejected. This pattern scan is a sanity check, not a proof about arbitrary data or historical commits.

## Upstream compatibility

The semantic `colors.toml` format drives Omarchy's generated application configs. No legacy `light.mode`, application configs or Lua files are shipped. Git-installed themes exclude top-level Lua files and `INSTALLED_THEME_DENIED` entries (`bin/omarchy-theme-set:36`, `:276-286`). `chromium.theme` is `236,235,232`, matching the background.

`icon_mark` is omitted so `bin/omarchy-theme-icon-palette:186-193` derives it. The unused `active_border_color` and `active_tab_background` keys and redundant `hyprland_active_border` override are absent. `hyprland_inactive_border` is retained because `default/themed/hyprland.lua.tpl:2` consumes it for the borders at `:8` and `:15`.

### Installed size

At the pinned commit, `bin/omarchy-theme-set:354` says `for entry in "$source"/*; do`; `:358` skips symlinks and denied top-level names; `:363-364` recurses with `stage_installed_dir "$entry" "$NEXT_THEME_PATH/$name"`; and `:366` copies files with `cp "$entry" "$NEXT_THEME_PATH/$name"`. The helper at `:325-332` recursively copies non-hidden entries, skipping symlinks. There is no configurable ignore list or installation allowlist; the shell glob excludes dotfiles. Documentation is copied too.

`previews/`, `src/`, and `tools/` are intentionally retained as regular files and are copied on **each theme switch**: approximately **0.78 MB** combined (780,606 bytes; previews 339,182, sources 370,769, tools 70,655; decimal MB, generated caches excluded).

## License

[MIT](LICENSE). Copyright (c) 2026 Jsmith8778. Wallpapers, vector sources, contour artwork, mockups, scripts and palette are original procedural work. No existing artwork was copied.
