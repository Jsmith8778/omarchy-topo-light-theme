# Topo Light validation report

**PASS topo-light validation: 45 checks passed, 0 failed.** Palette revision checked offline on 2026-11-27 against Omarchy **`cbd7139ac67b8ef421cf828507ac6f59e02c7c9b`**. Python 3.13.5, NumPy 2.5.5, Pillow 12.3.0.

## Reproduce this palette revision

Use the existing local upstream checkout; replace `<upstream>` with its location:

```sh
python3 tools/generate_previews.py
OMARCHY_PATH='<upstream>' bash '<upstream>/bin/omarchy-theme-color' --file colors.toml --all
python3 tools/validate.py --upstream '<upstream>'
```

No package installation, network access, git writes, commits or pushes were used. Wallpapers and SVG sources were not regenerated. Only `previews/palette.png` changed among this repository's image assets: it now includes the non-ANSI orange swatch and contrast figures. The existing preview generator reproduced the desktop/unlock previews, JPEG thumbnails and unlock asset byte-for-byte.

## Backend and limits

The upstream `bin/omarchy-agent-look-theme` ran **unmodified**, using **`tools/magick_shim/magick` (Pillow)** because real ImageMagick was unavailable. It returned **exit 0**, reported **three backgrounds** and **`problems: none`**. The shim computes all-channel image statistics and resizes/crops the first wallpaper to 1280 × 720. It ignores drawing/text operations; it does not validate upstream's drawn desktop layout. The repository previews are separately rendered illustrative Pillow mockups. No live Hyprland/Plymouth installation or theme switch was performed.

The validator enforces 114 accent/surface combinations ≥4.5:1, ANSI 1–15 on background ≥4.5:1, foreground and selection text ≥7:1, inactive border ≥3:1, red/green C* ≥25 and cyan C* ≥20. Orange must have C* ≥30, CIELCh hue 50–70°, and ΔE2000 ≥10 from red, bright_red, yellow, bright_yellow and brown. Both red/green pairs must have simulated ΔE2000 ≥10 under Machado and Viénot, with original and simulated lighter/darker Y ratios ≥1.6. ANSI 0 equals background and is exempt. The full tables and unchanged upstream look-check output appear below.

The preceding revision's offline math audit checked 20 published Sharma CIEDE2000 reference pairs, including zero-chroma and hue-wrap branches (maximum error 0.0000412), and 10,000 random cross-checks and symmetry cases. The unchanged derived Viénot matrix agrees with the conventional direct matrix within 1.6e-10. That revision also checked rejection of the previous red/green pairs and contrast regressions in its 84 matrix cells. Simulation cannot guarantee every viewer's perception.

This revision's in-memory regression checks confirm all 114 cells pass, each of the five added rows rejects a deliberately low-contrast colour, and the old orange fails on darker_background. A standard Sharma reference pair still returns ΔE2000 2.0425.

## Palette changes

| Key | Old hex | New hex |
| --- | --- | --- |
| `orange` | `#8f5c2c` | `#805020` |

Relative to theme HEAD `31dcb5f5`, all other keys, including every paper surface and selection colour, are unchanged. Orange's minimum contrast rises from 3.756:1 to 4.545:1. Its CIELCh values are L* 38.607, C* 38.808 and hue 66.162° (sRGB, D65, 2° observer). README contains the complete palette.

| Surface | Resolved hex | Orange contrast |
| --- | --- | ---: |
| background | `#ecebe8` | 5.708:1 |
| dark_background | `#e0dfdc` | 5.106:1 |
| darker_background | `#d4d3d0` | 4.545:1 |
| lighter_background | `#dcdad6` | 4.874:1 |
| selection | `#d8d7d3` | 4.725:1 |
| selection_background | `#d8d7d3` | 4.725:1 |

| Orange versus | ΔE2000 | Minimum |
| --- | ---: | ---: |
| red | 20.519 | 10 |
| bright_red | 23.963 | 10 |
| yellow | 12.039 | 10 |
| bright_yellow | 11.701 | 10 |
| brown | 11.380 | 10 |

## Upstream text-role audit

Inspection of `default/themed/*.tpl` and `bin/omarchy-theme-color` adds five named roles to the existing 14-row matrix. Every row uses the actual `--all` resolver output. The pair count is calculated from the role/surface lists.

| Added key | Text-role evidence in upstream | Minimum across surfaces |
| --- | --- | ---: |
| orange | `default/themed/vscode-theme.json.tpl:27,36-37`: enum members, numbers and booleans | 4.545:1 |
| accent | `default/themed/obsidian.css.tpl:27-28`: text accent; `btop.theme.tpl:11,17`: highlighted/selected text | 8.816:1 |
| light_foreground | `default/themed/btop.theme.tpl:23,29`: graph and process text | 7.833:1 |
| selection_foreground | `default/themed/ghostty.conf.tpl:5`, `helix.toml.tpl:90`: selected text | 10.884:1 |
| purple | `default/themed/foot.ini.tpl:17`: explicit regular5 foreground key; resolver `:259` aliases magenta | 4.546:1 |

Only orange needed a colour change. Brown is only passed into the Aether palette by `neovim.lua.tpl:27`; the supplied templates do not assign it to text. It is excluded from the matrix on that evidence, without assuming how the external plugin uses it (it would pass unchanged at 5.362:1). `bright_purple` is an unused resolver alias; `bright_magenta` already has a row. Canonical/short-name aliases need no duplicate rows. `foreground` and `bright_foreground` are existing ANSI roles, outside this non-ANSI addition.

The resolver's `cursor` aliases bright_foreground for cursor fill. Surface roles remain matrix columns: their occasional inverse text uses are on dark fills (`helix.toml.tpl:65-69`, `vscode-theme.json.tpl:68`), not on the six light surfaces. `lighter_background` also supplies a graphical btop gradient (`:87`). The inactive border retains its 3:1 border check. Inline `mix`/alpha expressions, including `pi.json.tpl:34-35` muted/dim text, are template expressions rather than named `--all` resolver keys; this matrix does not claim to test every composited expression.

## External light mockups

`../omarchy-topo-mockups/render_mockups.py:382` draws orange for Lua numbers; `used_colors_light.json` recorded the old hex for that role. Running `python3 render_mockups.py --engine pil --mode light` regenerated only the three light PNGs and their generated provenance. All 18 dark artifacts retained identical hashes and modification times. The explicit `python3 check_colors.py` rerun matches the updated `check_output.txt` and `mockup_report.md`:

```text
LIGHT PASS: 28 unique drawing colors (colors.toml=25, resolver-derived=0, documented-derived=3); 83 rendered source keys; 12 exact pixel samples; 3 PNGs at 1920x1080; 3 documented effects.
OVERALL PASS: 6 PNGs; 53 per-mode unique colors; 24 exact solid-pixel checks; no unknown colors.
```

## Deuteranopia measurements

Machado 2009 severity 1.0 and Viénot 1999's single-plane Brettel simplification use linear sRGB, gamut clipping and unquantized D65 Lab. Y ratios have no WCAG offset.

| Pair | Simulation | ΔE2000 ≥10 | Original Y ratio ≥1.6 | Simulated Y ratio ≥1.6 | Result |
| --- | --- | --- | --- | --- | --- |
| normal | Machado 2009 | 10.723 | 3.096 | 2.402 | PASS |
| normal | Viénot 1999 | 10.831 | 3.096 | 2.433 | PASS |
| bright | Machado 2009 | 11.954 | 4.410 | 3.378 | PASS |
| bright | Viénot 1999 | 12.001 | 4.410 | 3.426 | PASS |

## Surface matrix summary

| Surface | Hex | Minimum across 19 roles | Limiting role |
| --- | --- | --- | --- |
| `background` | `#ecebe8` | 5.70:1 | `dark_foreground` |
| `dark_background` | `#e0dfdc` | 5.10:1 | `dark_foreground` |
| `darker_background` | `#d4d3d0` | 4.54:1 | `dark_foreground` |
| `lighter_background` | `#dcdad6` | 4.86:1 | `dark_foreground` |
| `selection` | `#d8d7d3` | 4.72:1 | `dark_foreground` |
| `selection_background` | `#d8d7d3` | 4.72:1 | `dark_foreground` |

## Wallpaper and asset preservation

All wallpaper PNGs remain 3840 × 2160 and byte-identical to the baseline, as do SVG sources, JPEG thumbnails and `unlock.png`. Preview fonts use `fc-match` with a Pillow default fallback; text pixels can vary with fonts/library versions. Existing git metadata was not rewritten, and the public-file scan excludes git history.

| Wallpaper | PNG bytes | SVG bytes | JPEG bytes |
| --- | ---: | ---: | ---: |
| [![1-topo-light-ridge](previews/1-topo-light-ridge.jpg)](backgrounds/1-topo-light-ridge.png) **1-topo-light-ridge** | 560,695 | 106,460 | 95,843 |
| [![2-topo-light-peaks](previews/2-topo-light-peaks.jpg)](backgrounds/2-topo-light-peaks.png) **2-topo-light-peaks** | 733,132 | 165,663 | 102,548 |
| [![3-topo-light-basin](previews/3-topo-light-basin.jpg)](backgrounds/3-topo-light-basin.png) **3-topo-light-basin** | 518,627 | 98,646 | 90,775 |

| PNG | SHA-256 |
| --- | --- |
| `1-topo-light-ridge.png` | `3dd337737b3230c355ee6540c090d4761d70020ff39510b7bfa8c793ad48d0aa` |
| `2-topo-light-peaks.png` | `a7fb02900010aa73e831d996e43deb890f8cc5ca9aaf2969c3cf2d1a1fcbaff6` |
| `3-topo-light-basin.png` | `875404b2475539abd8782798484f3ca83b4ed839297408f3edc25e04d812ae8e` |

## Fresh validator output

The invocation was `python3 tools/validate.py --upstream '<upstream>'`. Paths in the captured output are normalized to `<upstream>`, `<repo>` and temporary placeholders.

```text
topo-light validation (offline)

PASS publishable files are regular files
PASS upstream HEAD matches pinned cbd7139ac67b8ef421cf828507ac6f59e02c7c9b
PASS parsed upstream INSTALLED_THEME_DENIED: alacritty.toml, foot.ini, ghostty.conf, kitty.conf, vscode.json
INFO All top-level *.lua files are also denied; upstream recursively copies other non-symlink entries, including source, previews and tools.
PASS denied top-level files absent
PASS bundled upstream themes discovered: 23
Bundled themes: catppuccin, catppuccin-latte, ethereal, everforest, flexoki-light, gruvbox, hackerman, jade-horse, kanagawa, last-horizon, lumon, lupine, matte-black, miasma, nord, retro-82, ristretto, rose-pine, solitude, starship, tokyo-night, vantablack, white

Bundled upstream inventory (observation, not a copy allowlist):
| File | Bundles | Requirement | topo-light |
| --- | ---: | --- | --- |
| btop.theme | 4/23 | optional | absent |
| chromium.theme | 5/23 | optional | present |
| colors.toml | 23/23 | required | present |
| keyboard.rgb | 2/23 | optional | absent |
| preview-unlock.png | 22/23 | optional | present |
| preview.png | 23/23 | required | present |
| shell.lock.toml | 1/23 | optional | absent |
| unlock.png | 22/23 | optional | present |
PASS all universally bundled non-denied files present
Dropped upstream files (excluded from requirements):
  hyprland.lua: 5/23 bundles; prohibited
  neovim.lua: 14/23 bundles; prohibited
  vscode.json: 15/23 bundles; prohibited
INFO The starship bundle lacks unlock and unlock-preview assets; this validator checks those separately below.
PASS configuration syntax checked: 1 .toml, 0 .css, 0 .ini
PASS colors.toml parsed
PASS palette includes all 27 supported bundled-theme keys and explicit selection roles
PASS dead, redundant, and derived palette overrides absent
PASS every palette color is #rrggbb
PASS palette mode = "light"
PASS chromium.theme contains one RGB triplet
PASS chromium.theme matches background RGB
PASS contrast uses upstream omarchy-theme-color --all (resolved ANSI, semantic accents, surfaces and selection)

| Role | Foreground | Background | Contrast | Minimum | Result |
| --- | --- | --- | ---: | ---: | --- |
| fg | #222222 | #ecebe8 | 13.35:1 | 7.0:1 | PASS |
| muted | #565656 | #ecebe8 | 6.16:1 | 4.5:1 | PASS |
| selection fg | #202020 | #d8d7d3 | 11.31:1 | 7.0:1 | PASS |
| fg on selection | #222222 | #d8d7d3 | 11.05:1 | 7.0:1 | PASS |
| muted on selection | #565656 | #d8d7d3 | 5.10:1 | 4.5:1 | PASS |
| accent | #303030 | #ecebe8 | 11.07:1 | 3.0:1 | PASS |
| dark_foreground | #5b5b5b | #ecebe8 | 5.70:1 | 4.5:1 | PASS |
| inactive border | #7e7e7e | #ecebe8 | 3.41:1 | 3.0:1 | PASS |
| ANSI 0 (background) | #ecebe8 | #ecebe8 | n/a | n/a | background |
| ANSI 1 (red) | #641611 | #ecebe8 | 10.58:1 | 4.5:1 | PASS |
| ANSI 2 (green) | #36652e | #ecebe8 | 5.76:1 | 4.5:1 | PASS |
| ANSI 3 (yellow) | #6b591a | #ecebe8 | 5.74:1 | 4.5:1 | PASS |
| ANSI 4 (blue) | #405177 | #ecebe8 | 6.62:1 | 4.5:1 | PASS |
| ANSI 5 (magenta) | #734f71 | #ecebe8 | 5.71:1 | 4.5:1 | PASS |
| ANSI 6 (cyan) | #00656c | #ecebe8 | 5.72:1 | 4.5:1 | PASS |
| ANSI 7 (foreground) | #222222 | #ecebe8 | 13.35:1 | 4.5:1 | PASS |
| ANSI 8 (muted) | #565656 | #ecebe8 | 6.16:1 | 4.5:1 | PASS |
| ANSI 9 (bright_red) | #4c0b08 | #ecebe8 | 12.96:1 | 4.5:1 | PASS |
| ANSI 10 (bright_green) | #2f5929 | #ecebe8 | 6.82:1 | 4.5:1 | PASS |
| ANSI 11 (bright_yellow) | #594615 | #ecebe8 | 7.62:1 | 4.5:1 | PASS |
| ANSI 12 (bright_blue) | #2c3a5e | #ecebe8 | 9.40:1 | 4.5:1 | PASS |
| ANSI 13 (bright_magenta) | #5d3b5c | #ecebe8 | 7.84:1 | 4.5:1 | PASS |
| ANSI 14 (bright_cyan) | #004f58 | #ecebe8 | 7.80:1 | 4.5:1 | PASS |
| ANSI 15 (bright_foreground) | #161616 | #ecebe8 | 15.18:1 | 4.5:1 | PASS |
PASS contrast thresholds: fg and selection text 7:1; muted, dark_foreground and ANSI 1–15 4.5:1; accent and inactive border 3:1

Full accent-on-surface contrast matrix (minimum 4.5:1 in every cell):
| Role | background | dark_background | darker_background | lighter_background | selection | selection_background | Minimum | Result |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| red | 10.58:1 | 9.47:1 | 8.43:1 | 9.04:1 | 8.76:1 | 8.76:1 | 8.43:1 | PASS |
| yellow | 5.74:1 | 5.13:1 | 4.57:1 | 4.90:1 | 4.75:1 | 4.75:1 | 4.57:1 | PASS |
| green | 5.76:1 | 5.15:1 | 4.59:1 | 4.92:1 | 4.77:1 | 4.77:1 | 4.59:1 | PASS |
| cyan | 5.72:1 | 5.12:1 | 4.56:1 | 4.89:1 | 4.74:1 | 4.74:1 | 4.56:1 | PASS |
| blue | 6.62:1 | 5.92:1 | 5.27:1 | 5.65:1 | 5.48:1 | 5.48:1 | 5.27:1 | PASS |
| magenta | 5.71:1 | 5.11:1 | 4.55:1 | 4.87:1 | 4.73:1 | 4.73:1 | 4.55:1 | PASS |
| bright_red | 12.96:1 | 11.60:1 | 10.32:1 | 11.07:1 | 10.73:1 | 10.73:1 | 10.32:1 | PASS |
| bright_yellow | 7.62:1 | 6.82:1 | 6.07:1 | 6.51:1 | 6.31:1 | 6.31:1 | 6.07:1 | PASS |
| bright_green | 6.82:1 | 6.10:1 | 5.43:1 | 5.83:1 | 5.65:1 | 5.65:1 | 5.43:1 | PASS |
| bright_cyan | 7.80:1 | 6.97:1 | 6.21:1 | 6.66:1 | 6.45:1 | 6.45:1 | 6.21:1 | PASS |
| bright_blue | 9.40:1 | 8.41:1 | 7.49:1 | 8.03:1 | 7.78:1 | 7.78:1 | 7.49:1 | PASS |
| bright_magenta | 7.84:1 | 7.02:1 | 6.25:1 | 6.70:1 | 6.49:1 | 6.49:1 | 6.25:1 | PASS |
| muted | 6.16:1 | 5.51:1 | 4.90:1 | 5.26:1 | 5.10:1 | 5.10:1 | 4.90:1 | PASS |
| dark_foreground | 5.70:1 | 5.10:1 | 4.54:1 | 4.86:1 | 4.72:1 | 4.72:1 | 4.54:1 | PASS |
| orange | 5.71:1 | 5.11:1 | 4.55:1 | 4.87:1 | 4.72:1 | 4.72:1 | 4.55:1 | PASS |
| accent | 11.07:1 | 9.90:1 | 8.82:1 | 9.45:1 | 9.16:1 | 9.16:1 | 8.82:1 | PASS |
| light_foreground | 9.84:1 | 8.80:1 | 7.83:1 | 8.40:1 | 8.14:1 | 8.14:1 | 7.83:1 | PASS |
| selection_foreground | 13.67:1 | 12.23:1 | 10.88:1 | 11.67:1 | 11.31:1 | 11.31:1 | 10.88:1 | PASS |
| purple | 5.71:1 | 5.11:1 | 4.55:1 | 4.87:1 | 4.73:1 | 4.73:1 | 4.55:1 | PASS |
| Surface minimum | 5.70:1 | 5.10:1 | 4.54:1 | 4.86:1 | 4.72:1 | 4.72:1 | 4.54:1 | PASS |
PASS all 114 accent-on-surface pairs >=4.5:1

CIELAB D65 chroma and relative luminance:
| Role | Hex | L* | C* | Relative luminance | Minimum C* | Result |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| red | #641611 | 21.30 | 41.98 | 0.0332 | 25 | PASS |
| green | #36652e | 38.36 | 38.29 | 0.1029 | 25 | PASS |
| cyan | #00656c | 38.53 | 24.58 | 0.1039 | 20 | PASS |
| yellow | #6b591a | 38.46 | 37.38 | 0.1035 | diagnostic | PASS |
| blue | #405177 | 34.61 | 24.14 | 0.0831 | diagnostic | PASS |
| magenta | #734f71 | 38.60 | 25.15 | 0.1043 | diagnostic | PASS |
| bright_red | #4c0b08 | 14.37 | 35.14 | 0.0179 | 25 | PASS |
| bright_green | #2f5929 | 33.79 | 34.44 | 0.0791 | 25 | PASS |
| bright_cyan | #004f58 | 30.15 | 20.63 | 0.0630 | 20 | PASS |
| bright_yellow | #594615 | 30.78 | 31.39 | 0.0656 | diagnostic | PASS |
| bright_blue | #2c3a5e | 24.86 | 23.93 | 0.0437 | diagnostic | PASS |
| bright_magenta | #5d3b5c | 29.98 | 25.03 | 0.0623 | diagnostic | PASS |
| orange | #805020 | 38.61 | 38.81 | 0.1043 | diagnostic | PASS |
| brown | #624c3b | 34.15 | 15.19 | 0.0808 | diagnostic | PASS |
PASS red/green C* >=25 and cyan C* >=20, normal and bright

| Distinctness diagnostic | Delta E76 | Delta E2000 | Lighter/darker Y ratio |
| --- | ---: | ---: | ---: |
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
PASS orange CIELCh: C* 38.808 >=30; hue 66.162 degrees in [50, 70]

| Orange separation | Delta E2000 | Minimum | Result |
| --- | ---: | ---: | --- |
| orange / red | 20.519 | 10 | PASS |
| orange / bright_red | 23.963 | 10 | PASS |
| orange / yellow | 12.039 | 10 | PASS |
| orange / bright_yellow | 11.701 | 10 | PASS |
| orange / brown | 11.380 | 10 | PASS |
PASS orange Delta E2000 >=10 from red, bright_red, yellow, bright_yellow and brown
INFO Deuteranopia: Machado 2009 severity 1.0 and Vienot 1999 single-plane Brettel simplification; linear sRGB projection, [0,1] gamut clipping, D65 Lab, unquantized CIEDE2000.

| Red/green pair | Simulation | Delta E2000 | Minimum | Original Y ratio | Simulated Y ratio | Minimum Y ratio | Result |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| normal | Machado 2009 | 10.723 | 10 | 3.096 | 2.402 | 1.6 | PASS |
| normal | Vienot 1999 | 10.831 | 10 | 3.096 | 2.433 | 1.6 | PASS |
| bright | Machado 2009 | 11.954 | 10 | 4.410 | 3.378 | 1.6 | PASS |
| bright | Vienot 1999 | 12.001 | 10 | 4.410 | 3.426 | 1.6 | PASS |
PASS both red/green pairs: simulated Delta E2000 >=10 in both models; original and simulated lighter/darker Y ratios >=1.6
PASS retained hyprland_inactive_border is consumed by upstream template
PASS exactly three light wallpapers present: 3
PASS backgrounds/1-topo-light-ridge.png: 3840x2160, 560,695 bytes (minimum 4K, below 5 MB)
INFO backgrounds/1-topo-light-ridge.png: normalized RGB mean 0.908915, standard deviation 0.048927
PASS matching source src/1-topo-light-ridge.svg
PASS previews/1-topo-light-ridge.jpg: 960x540 (expected 960x540)
PASS backgrounds/2-topo-light-peaks.png: 3840x2160, 733,132 bytes (minimum 4K, below 5 MB)
INFO backgrounds/2-topo-light-peaks.png: normalized RGB mean 0.906965, standard deviation 0.053171
PASS matching source src/2-topo-light-peaks.svg
PASS previews/2-topo-light-peaks.jpg: 960x540 (expected 960x540)
PASS backgrounds/3-topo-light-basin.png: 3840x2160, 518,627 bytes (minimum 4K, below 5 MB)
INFO backgrounds/3-topo-light-basin.png: normalized RGB mean 0.910255, standard deviation 0.045589
PASS matching source src/3-topo-light-basin.svg
PASS previews/3-topo-light-basin.jpg: 960x540 (expected 960x540)
PASS exactly three matching SVG sources present: 3
PASS exactly three matching JPG thumbnails present: 3
PASS SVG XML parsed: src/1-topo-light-ridge.svg (106,460 bytes)
PASS SVG XML parsed: src/2-topo-light-peaks.svg (165,663 bytes)
PASS SVG XML parsed: src/3-topo-light-basin.svg (98,646 bytes)
PASS preview.png: 2560x1440 (expected 2560x1440)
PASS preview-unlock.png: 1920x1080 (expected 1920x1080)
PASS previews/palette.png: 960x540 (expected 960x540)
PASS unlock.png: 800x188 RGBA, transparent background
PASS Pillow magick shim is executable
INFO look-check magick: Pillow shim (tools/magick_shim/magick); RGB image statistics and background crop only; drawing operations ignored.

Upstream look-check output:
screenshot: <tempfile>
backgrounds: 3 (1-topo-light-ridge.png, 2-topo-light-peaks.png, 3-topo-light-basin.png)
problems: none
PASS unmodified upstream look check: exit 0, problems: none
PASS upstream look-check output image: 1280x720
PASS privacy scan of 23 publishable files: no email, unapproved hostname, or absolute machine path
INFO Privacy scope: filenames, text, Python comments/string literals, and decoded image metadata; excludes git/environment/cache metadata and recognized file suffixes. URL exceptions: exact W3C SVG namespace; GitHub owner and upstream repository links in Markdown docs only.

PASS topo-light validation: 45 checks passed, 0 failed.
```
