# Hannah Montana — Omarchy Theme

A vibrant, glamorous purple & hot-pink Y2K theme for [Omarchy](https://omarchy.org), inspired by the iconic **Hannah Montana** aesthetic and the color palette from [rosakodu/ppqt-themes](https://github.com/rosakodu/ppqt-themes/tree/main/hannah-montana).

![Hannah Montana Theme Preview](preview.png)

## Installation

Install directly with Omarchy:

```bash
omarchy theme install https://github.com/Agwanwyn/omarchy-hannah-montana-theme.git
omarchy theme set "Hannah Montana"
```

Or open `Super + Space → Install → Style → Theme` and paste:

```text
https://github.com/Agwanwyn/omarchy-hannah-montana-theme
```

## Included Wallpapers

All wallpapers are provided in `.webp` format (`1920×1080`) under `backgrounds/`:

1. `1-omarchy-gold.webp` — Omarchy logo laid out in sparkling gold rhinestones (`#E8BE1C`) on deep purple (`#4a0e5c`).
2. `2-omarchy-white.webp` — Omarchy logo in white diamond rhinestones on soft purple velvet (`#4a0e5c`).
3. `3-hannah-montana-editorial.webp` — Monochrome hot-pink & dark-purple zine poster with *"You get the best of both worlds"* typography.
4. `4-hannah-montana-pattern.webp` — Shimmering `#7B1799` purple repeating logo pattern.
5. `5-hannah-montana-collage.webp` — Hannah Montana poster collage.

## Color Palette

Defined in `colors.toml` (`mode = "dark"`). Omarchy automatically generates matching configs for terminals, `btop`, Hyprland, Neovim, VS Code, the shell, Obsidian, Chromium, fcitx5, and keyboard backlight.

| Role | Color |
| --- | --- |
| Background | `#4a0e5c` |
| Dark Background | `#2d0638` |
| Darker Background | `#290430` |
| Lighter Background | `#6a1482` |
| Selection | `#7d1999` |
| Muted | `#9c57b8` |
| Foreground | `#ffe6f7` |
| Accent / Magenta | `#ff69b4` |
| Icon Mark (Deep Pink) | `#ff1493` |
| Bright Magenta | `#ff85c0` |

## Optional: Matching Fastfetch Logo Color

Omarchy does not currently include a built-in `fastfetch` theme template. To make your fastfetch ASCII logo match the theme's hot-pink accent automatically, change the logo color in `~/.config/fastfetch/config.jsonc` from `"green"` to `"magenta"`:

```jsonc
"logo": {
  "color": { "1": "magenta" }
}
```

## Credits

- Base color palette inspiration: [rosakodu/ppqt-themes/hannah-montana](https://github.com/rosakodu/ppqt-themes/tree/main/hannah-montana)

## License

[MIT](LICENSE)
