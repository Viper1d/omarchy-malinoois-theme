# Malinoois

![Mode: Dark](https://img.shields.io/badge/mode-dark-101112?style=flat-square&labelColor=070809)
![Accent: #e68e0d](https://img.shields.io/badge/accent-%23e68e0d-e68e0d?style=flat-square&labelColor=070809)
![Wallpapers: 5 + Intros](https://img.shields.io/badge/wallpapers-5%20%2B%2060fps%20intros-eab308?style=flat-square&labelColor=070809)
![License: MIT](https://img.shields.io/badge/license-MIT-c8cacc?style=flat-square&labelColor=070809)

A dark obsidian and amber-gold theme for [Omarchy](https://omarchy.org/), inspired by **Matte Black** and built around moody Belgian Malinois artwork. Ships full `#e68e0d` amber borders across windows, menus, and launcher overlays, high-contrast yellow text accents, **5 custom `1920×1080` wallpapers**, and **5 matching `60fps` zoom-in intro videos**.

![Malinoois desktop preview](preview.png)

## Quick Start

### Install

```bash
omarchy theme install https://github.com/Viper1d/omarchy-malinoois-theme.git
```

Or via the menu: **Super + Space → Install → Style → Theme**, then paste the repository URL above.

### Switch

Press **Super + Ctrl + T** (or **Appearance → Theme**) and pick **Malinoois**, or run:

```bash
omarchy theme set "Malinoois"
```

### Update

```bash
omarchy theme update
```

Or manually:

```bash
git -C ~/.config/omarchy/themes/malinoois pull
omarchy theme set "Malinoois"
```

### Remove

Switch to another theme first, then remove it:

```bash
omarchy theme set "Tokyo Night"
omarchy theme remove malinoois
```

## Color Palette

Built on cool matte-obsidian neutrals with `#e68e0d` amber-gold highlights, readable yellow text tokens, and restrained crimson alerts. Body text (`foreground` on `background`) meets **11.5:1** contrast; every accent and ANSI color clears **3.4:1** or higher.

| Role | Token | Hex | Contrast vs `#101112` |
| --- | --- | --- | --- |
| Background | `background` | `#101112` | — |
| Surface (dark / darker) | `dark_background` / `darker_background` | `#0b0c0d` / `#070809` | — |
| Surface (lighter) | `lighter_background` | `#1b1d1f` | — |
| Selection / muted | `selection` / `muted` | `#2a2c30` / `#36393e` | — |
| Foreground | `foreground` | `#c8cacc` | 11.50:1 |
| Bright foreground | `bright_foreground` | `#e6e8ea` | 15.39:1 |
| Light / dark foreground | `light_foreground` / `dark_foreground` | `#929599` / `#66696e` | 6.28:1 / 3.43:1 |
| **Accent / borders** | `accent` | `#e68e0d` | **7.42:1** |
| Red / bright red | `red` / `bright_red` | `#d35f5f` / `#e26d6d` | 5.02:1 / 5.98:1 |
| Yellow / bright yellow | `yellow` / `bright_yellow` | `#eab308` / `#fde047` | 9.86:1 / 14.34:1 |
| Green / bright green | `green` / `bright_green` | `#ffc107` / `#ffd54f` | 11.60:1 / 13.40:1 |
| Blue / bright blue | `blue` / `bright_blue` | `#e68e0d` / `#f59e0b` | 7.42:1 / 8.80:1 |
| Orange / brown | `orange` / `brown` | `#d97706` / `#92623a` | 5.93:1 / 3.63:1 |
| Cyan / bright cyan | `cyan` / `bright_cyan` | `#c8cacc` / `#eceeef` | 11.50:1 / 16.24:1 |
| Magenta / bright magenta | `magenta` / `bright_magenta` | `#d35f5f` / `#c95050` | 5.02:1 / 4.27:1 |

![Malinoois palette preview](docs/palette.png)

## Consistent Amber Shell Borders (`shell.toml`)

Omarchy's default `shell.toml.tpl` styles menus, the app launcher, and tooltips with `hyprland.active-border-foreground` (silver-grey). Malinoois ships a color-only [`shell.toml`](shell.toml) override so the whole desktop shares the same `#e68e0d` amber border treatment:

- **Menus & Launcher** (plus inherited clipboard & emoji overlays): `#e68e0d` outer border (`1.0` alpha) and selected-item border (`0.65` alpha)
- **Tooltips**: `#e68e0d` border
- **Interactive controls**: `#e68e0d` on hover (`0.55` alpha), focus (`0.70` alpha), and selected (`1.0` alpha) states
- **Popups, notifications, polkit, lock input, image picker**: `#e68e0d` borders (matching `colors.toml` accent)

## Wallpapers & Zoom-In Intros

All five wallpapers are `1920×1080` stills stored directly in `backgrounds/`, each paired with a matching `1920×1080` `60fps` `3.2s` H.264 (`yuv420p`) zoom-in intro video in `backgrounds/intros/` that ends seamlessly on its still frame.

| File | Description | Companion Intro |
| --- | --- | --- |
| `0-malinoois.jpg` | Near-black Onyx landscape with `#e68e0d` amber focus on the Malinois | `intros/0-malinoois.mp4` |
| `1-malinoois-stealth.jpg` | Ultra-dark obsidian void landscape with high-contrast monochrome dog focus | `intros/1-malinoois-stealth.mp4` |
| `2-malinoois-portrait.jpg` | Tight close-up portrait against an almost-black landscape with subtle amber rim | `intros/2-malinoois-portrait.mp4` |
| `3-malinoois-amber.jpg` | Deep Onyx scene with muted yellowish-amber mist and distant skyline | `intros/3-malinoois-amber.mp4` |
| `4-malinoois-golden.jpg` | Golden-amber skyline with a vertical near-black-to-amber sky gradient | `intros/4-malinoois-golden.mp4` |

![Malinoois wallpaper collection](docs/wallpapers.jpg)

### Wallpaper & intro commands

```bash
# Cycle through all 5 wallpapers
omarchy theme bg next

# Toggle login / theme-switch zoom-in intro videos
omarchy theme bg intro enable
omarchy theme bg intro disable
```

## Omarchy Marketplace Compliance

This repository ships only color configuration (`colors.toml`, `shell.toml`), media (`backgrounds/`, `backgrounds/intros/`), documentation, and previews. It contains:

- No `.lua` files
- No terminal configs (`alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`)
- No `vscode.json`
- No symlinks, scripts, or binaries

Omarchy generates every application's theme automatically from `colors.toml` on install and update. The boot splash and login screen also pick up `background`, `foreground`, `accent`, and `red` automatically.

## Changelog

### v1.0.1
- Replaced `preview.png` with a live `1920×1080` Omarchy desktop screenshot (`preview.png`).
- Added full palette contrast table, swatch preview (`docs/palette.png`), `shell.toml` breakdown, and wallpaper/intro guide to `README.md`.

### v1.0.0
- Initial release with `colors.toml`, amber-bordered `shell.toml` override, 5 custom `1920×1080` wallpapers, and 5 matching `60fps` zoom-in intro videos.

## License

MIT — see [LICENSE](LICENSE).
