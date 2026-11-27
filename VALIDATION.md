# Topo Light validation report

**PASS topo-light validation: 43 checks passed, 0 failed.** Checked offline against Omarchy **`cbd7139ac67b8ef421cf828507ac6f59e02c7c9b`**. Python 3.13.5, NumPy 2.5.5, Pillow 12.3.0.

## Reproduce

```sh
git clone https://github.com/basecamp/omarchy.git ../omarchy
git -C ../omarchy checkout cbd7139ac67b8ef421cf828507ac6f59e02c7c9b
python3 tools/generate_wallpapers.py
python3 tools/generate_previews.py
python3 tools/validate.py --upstream ../omarchy
```

No package installation or network access was used for this run; the supplied local checkout was read only. No git writes, commits, or pushes were performed.

## Backend and limits

The upstream `bin/omarchy-agent-look-theme` ran **unmodified**, using **`tools/magick_shim/magick` (Pillow)** because real ImageMagick was unavailable. It returned **exit 0**, reported **three backgrounds** and **`problems: none`**. The shim computes normalized all-channel image mean and standard deviation; it resizes/crops the first wallpaper to 1280 × 720. It deliberately ignores drawing and text operations, so its output does not validate upstream's drawn desktop layout. The separately generated repository previews are full illustrative Pillow mockups.

Upstream's thresholds are foreground ≥7:1, accent/dark_foreground/red/green/yellow/blue ≥3:1, foreground on selection ≥4.5:1, wallpaper dimensions ≥1920 × 1080, standard deviation ≥0.02, and dark-mode wallpaper mean ≤0.65. This theme additionally enforces all ANSI 1–15 and muted ≥4.5:1, selection foreground and muted on selection ≥4.5:1, inactive border ≥3:1, red/green C* ≥25, cyan C* ≥20 and green/red luminance ≥1.3 for normal and bright pairs. ANSI 0 is the background and is exempt.

Colour readings and copy behavior were verified from the pinned source. A live Hyprland/Plymouth installation or theme switch was not performed. Existing commit metadata was not rewritten; the publishable-file scan excludes git history.

## Wallpaper sizes and reproduction

All wallpapers are 3840 × 2160. Their PNG bytes match the original pre-split assets. Renaming the light files preserves seeds 2704–2706 and their original terrain parameters. SVGs were regenerated with the literal standard namespace; their geometry is unchanged. Preview fonts are resolved using `fc-match`, with a Pillow default fallback; text pixels can differ on another font/library setup.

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

## Contrast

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

## CIELAB chroma and luminance separation

D65 sRGB, 2° observer. Ratios use green Y / red Y, not WCAG contrast. ΔE76 is informative; no colour-vision simulation is claimed.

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

## Judgment calls

- The warm paper base matches the wallpaper; all secondary surfaces follow bundled light-theme direction. Bright ANSI variants use deeper colours for readable emphasis.
- The inactive border remains because upstream consumes it. Its contrast is 3.41:1. Derived icon marks and unused/redundant overrides are removed.
- The light artwork lives only in the separate light theme. Each generator contains only its own three designs; the fixed seeds and algorithm preserve artwork.
- Source, preview and tool directories remain ordinary directories. Upstream copies their 766,505 bytes (about 0.77 MB) on every switch; see [installed size](README.md#installed-size) for exact source lines.
- The only hostname exceptions are the exact W3C SVG namespace, and the two approved GitHub owner/repository prefixes in documentation. The pattern scan cannot certify historical git metadata.

## Complete validator output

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
PASS contrast uses upstream omarchy-theme-color --all (resolved ANSI, fg, bg, muted)

| Role | Foreground | Background | Contrast | Minimum | Result |
| --- | --- | --- | ---: | ---: | --- |
| fg | #222222 | #ecebe8 | 13.35:1 | 7.0:1 | PASS |
| muted | #5c5c5c | #ecebe8 | 5.61:1 | 4.5:1 | PASS |
| selection fg | #202020 | #d8d7d3 | 11.31:1 | 4.5:1 | PASS |
| fg on selection | #222222 | #d8d7d3 | 11.05:1 | 4.5:1 | PASS |
| muted on selection | #5c5c5c | #d8d7d3 | 4.64:1 | 4.5:1 | PASS |
| accent | #303030 | #ecebe8 | 11.07:1 | 3.0:1 | PASS |
| dark_foreground | #646464 | #ecebe8 | 4.96:1 | 3.0:1 | PASS |
| inactive border | #7e7e7e | #ecebe8 | 3.41:1 | 3.0:1 | PASS |
| ANSI 0 (background) | #ecebe8 | #ecebe8 | n/a | n/a | background |
| ANSI 1 (red) | #943b35 | #ecebe8 | 6.00:1 | 4.5:1 | PASS |
| ANSI 2 (green) | #3e7135 | #ecebe8 | 4.87:1 | 4.5:1 | PASS |
| ANSI 3 (yellow) | #776027 | #ecebe8 | 5.05:1 | 4.5:1 | PASS |
| ANSI 4 (blue) | #4b5e82 | #ecebe8 | 5.47:1 | 4.5:1 | PASS |
| ANSI 5 (magenta) | #795477 | #ecebe8 | 5.26:1 | 4.5:1 | PASS |
| ANSI 6 (cyan) | #006970 | #ecebe8 | 5.41:1 | 4.5:1 | PASS |
| ANSI 7 (foreground) | #222222 | #ecebe8 | 13.35:1 | 4.5:1 | PASS |
| ANSI 8 (muted) | #5c5c5c | #ecebe8 | 5.61:1 | 4.5:1 | PASS |
| ANSI 9 (bright_red) | #742c27 | #ecebe8 | 8.26:1 | 4.5:1 | PASS |
| ANSI 10 (bright_green) | #2f5929 | #ecebe8 | 6.82:1 | 4.5:1 | PASS |
| ANSI 11 (bright_yellow) | #594615 | #ecebe8 | 7.62:1 | 4.5:1 | PASS |
| ANSI 12 (bright_blue) | #344567 | #ecebe8 | 8.03:1 | 4.5:1 | PASS |
| ANSI 13 (bright_magenta) | #5d3b5c | #ecebe8 | 7.84:1 | 4.5:1 | PASS |
| ANSI 14 (bright_cyan) | #004f58 | #ecebe8 | 7.80:1 | 4.5:1 | PASS |
| ANSI 15 (bright_foreground) | #161616 | #ecebe8 | 15.18:1 | 4.5:1 | PASS |
PASS contrast thresholds: fg 7:1; muted, selection text and ANSI 1–15 4.5:1; accent, dark_foreground and inactive border 3:1

CIELAB D65 chroma and relative luminance:
| Role | Hex | L* | C* | Relative luminance | Minimum C* | Result |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| red | #943b35 | 37.27 | 43.53 | 0.0968 | 25 | PASS |
| green | #3e7135 | 42.90 | 40.94 | 0.1309 | 25 | PASS |
| cyan | #006970 | 40.03 | 25.28 | 0.1127 | 20 | PASS |
| yellow | #776027 | 41.90 | 35.25 | 0.1243 | diagnostic | PASS |
| blue | #4b5e82 | 39.77 | 22.58 | 0.1111 | diagnostic | PASS |
| magenta | #795477 | 40.80 | 25.64 | 0.1174 | diagnostic | PASS |
| bright_red | #742c27 | 28.54 | 36.89 | 0.0566 | 25 | PASS |
| bright_green | #2f5929 | 33.79 | 34.44 | 0.0791 | 25 | PASS |
| bright_cyan | #004f58 | 30.15 | 20.63 | 0.0630 | 20 | PASS |
| bright_yellow | #594615 | 30.78 | 31.39 | 0.0656 | diagnostic | PASS |
| bright_blue | #344567 | 29.32 | 22.29 | 0.0597 | diagnostic | PASS |
| bright_magenta | #5d3b5c | 29.98 | 25.03 | 0.0623 | diagnostic | PASS |
| orange | #8f5c2c | 43.77 | 39.00 | 0.1368 | diagnostic | PASS |
| brown | #624c3b | 34.15 | 15.19 | 0.0808 | diagnostic | PASS |
PASS red/green C* >=25 and cyan C* >=20, normal and bright

| Red/green pair | Green / red luminance | Minimum | Result |
| --- | ---: | ---: | --- |
| normal | 1.352 | 1.3 | PASS |
| bright | 1.397 | 1.3 | PASS |
PASS normal red/green luminance separation >= 1.3
PASS bright red/green luminance separation >= 1.3

| Distinctness diagnostic | Delta E76 |
| --- | ---: |
| red / bright_red | 10.97 |
| green / bright_green | 11.20 |
| yellow / bright_yellow | 11.77 |
| blue / bright_blue | 10.49 |
| magenta / bright_magenta | 10.83 |
| cyan / bright_cyan | 11.25 |
| orange / brown | 25.68 |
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

PASS topo-light validation: 43 checks passed, 0 failed.
```
