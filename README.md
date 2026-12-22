# Malinoois

A dark obsidian and amber-gold theme for [Omarchy](https://omarchy.org/), inspired by Matte Black with custom Belgian Malinois artwork, full amber borders across apps and shell menus, and matching 60fps zoom-in login intro videos for every wallpaper.

![Malinoois theme preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/Viper1d/omarchy-malinoois-theme.git
```

## Update

```bash
git -C ~/.config/omarchy/themes/malinoois pull
omarchy theme set "Malinoois"
```

## Uninstall

Switch to another theme, then remove the directory:

```bash
omarchy theme set "Tokyo Night"
rm -rf ~/.config/omarchy/themes/malinoois
```

## What's Included

- **`colors.toml`** — Obsidian dark surfaces (`#101112` background, `#c8cacc` foreground at 11.5:1 contrast), `#e68e0d` amber-gold accent and borders, readable yellow text tokens (`#eab308`, `#ffc107`, `#fde047`), and muted crimson error/alert tones (`#d35f5f`).
- **`shell.toml`** — Color-only shell override so menus, app launcher, tooltips, popups, notifications, lock input, polkit dialogs, and hovered/focused controls all share the `#e68e0d` amber border.
- **`backgrounds/`** — 5 custom `1920x1080` wallpapers:
  1. `0-malinoois.jpg` — Near-black Onyx landscape with `#e68e0d` amber focus on the Malinois
  2. `1-malinoois-stealth.jpg` — Ultra-dark obsidian void landscape with chiaroscuro dog focus
  3. `2-malinoois-portrait.jpg` — Tight close-up portrait against an almost-black landscape with subtle amber tint
  4. `3-malinoois-amber.jpg` — Deep Onyx scene with muted yellowish-amber mist and skyline
  5. `4-malinoois-golden.jpg` — Golden-amber skyline with a vertical near-black-to-amber sky gradient
- **`backgrounds/intros/`** — Matching `1920x1080`, `60fps`, `3.2s` H.264 (`yuv420p`) zoom-in intro videos for all 5 wallpapers (automatically used when Omarchy background intros are enabled).

![Malinoois wallpapers](docs/wallpapers.jpg)

Cycle between wallpapers anytime with:

```bash
omarchy theme bg next
```

Toggle background intro animations with:

```bash
omarchy theme bg intro enable
omarchy theme bg intro disable
```

## Omarchy Repo Compliance

Contains only color configs (`colors.toml`, `shell.toml`), media (`backgrounds/`, `backgrounds/intros/`), and documentation/previews. Ships zero `.lua` files, zero terminal configs, zero `vscode.json`, zero symlinks, and zero install scripts—everything else is generated automatically by Omarchy from `colors.toml`.

## Changelog

### v1.0.0
- Initial release with `colors.toml`, amber-bordered `shell.toml` override, 5 custom `1920x1080` wallpapers, and 5 matching `60fps` zoom-in intro videos.

## License

MIT — see [LICENSE](LICENSE).
