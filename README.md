# Koi Pond · Dracula

A moonlit pixel pond for the Omarchy desktop, painted in Dracula. Omarchy theme by [Stephen Castel](https://github.com/nuhrds01-cmd).

Koi circle the water, lilies drift, and the bar, terminal, and window edges use the same charcoal, purple, and cyan. The wallpaper is that pond, looping. The palette is [Dracula](https://draculatheme.com).

![Share card for Koi Pond · Dracula: a pixel koi and purple lily on the right, the theme name on a dark panel](promo/social.png)

## Install

```bash
omarchy theme install https://github.com/nuhrds01-cmd/omarchy-koi-pond-dracula-theme
```

Or open the Omarchy menu with `Super + Space`, choose **Install > Style > Theme**, and paste that URL. It appears in the theme list as **koi-pond-dracula**.

`Super + Ctrl + T` opens the theme switcher. `Super + Ctrl + W` cycles wallpapers. Applying the theme selects the animated pond. Four other moments of the same water are stills you can switch to.

## The pond

![Full-bleed wallpaper of the pixel koi pond](promo/wallpaper.png)

The wallpaper is the theme's own artwork: a 2560×1440 still of the pond, and a silent loop of the same picture. Four koi keep a circuit of the pond: kohaku, sanke, showa, and utsuri. Three larger koi cross the frame. Rose and violet lilies, stones, ripples, and small sparks sit in the water, with a purple glow in one corner and a blue glow in the other.

The original laps take a few minutes and never land on the same beat, so a straight recording cannot repeat. Here each lap is 48 seconds. The still is the loop's first frame, the end of the loop leads back into it, and Omarchy plays that loop in the still's place. That pair is `1-koi-pond`, and it is the one the theme applies. The lock screen, and the desktop on battery or with animations off, show that still.

Four more stills are other moments from the same lap, with no loop of their own: `2-open-water` (the fish along the top), `3-crossing` (two large koi through the middle), `4-lower-pond` (the school toward the violet lily), and `5-rising` (a koi climbing on the left).

`preview.png` is the picture in the theme switcher: one frame of this wallpaper.

## Windows, terminal, and bar

![Desktop preview with a bar, a terminal, and the koi pond wallpaper](promo/desktop.png)

![Terminal preview with Dracula color blocks on the pond](promo/terminal.png)

![Two windows on the pond, the focused one edged in purple fading to cyan](promo/windows.png)

The focused window border runs from Dracula purple into cyan at 45 degrees. Idle windows sit on the current-line gray, `#44475a`. Text is `#f8f8f2` on `#282a36`. Selection is that same current-line gray. Comments and other quiet chrome use Dracula's comment blue, `#6272a4`. Focus and the accent are the purple, `#bd93f9`.

Omarchy builds the rest of the desktop from this palette:

- Terminals: Foot, Alacritty, Ghostty, and Kitty
- Editors: Neovim, Helix, and VS Code
- The activity monitor, btop
- Chromium browsers: Chrome, Edge, and Brave
- Hyprland, and Qt apps
- The shell: top bar, menu, notifications, on-screen display, and lock screen
- Keyboard backlight, the input method, and the screen-share picker
- App icons that take their color from the theme (the icon set itself is chosen under **Appearance > Icons**)

In Obsidian, choose the Omarchy theme under **Appearance > Themes**.

Boot and login draw the Omarchy logo in purple on the charcoal background, the password field in the foreground color, and a wrong password in red. On Apple Silicon, the drive-password screen keeps Omarchy's default look.

The theme is dark (`mode = "dark"`), so those apps follow dark mode with it.

## Palette

![Palette bar over the pond: background, foreground, accent, cyan, red, green, magenta, and yellow](promo/palette.png)

| Role | Hex | Role | Hex |
| --- | --- | --- | --- |
| background | `#282a36` | foreground | `#f8f8f2` |
| dark background | `#21222c` | light foreground | `#edeef5` |
| darker background | `#191a21` | bright foreground | `#ffffff` |
| lighter background | `#343746` | dark foreground | `#999aa3` |
| selection | `#44475a` | accent | `#bd93f9` |
| muted | `#6272a4` | cyan | `#8be9fd` |
| red | `#ff5555` | green | `#50fa7b` |
| orange | `#ffb86c` | yellow | `#f1fa8c` |
| magenta | `#ff79c6` | blue | `#bd93f9` |
| brown | `#947151` | | |

Dracula's blue is purple, so the blue slot is `#bd93f9`, the same color as the accent. Brown is the gold used for search matches in the original theme, `#947151`, kept dark enough to read on the pond.

| Bright | Hex | Bright | Hex |
| --- | --- | --- | --- |
| red | `#ff6e6e` | green | `#69ff94` |
| yellow | `#ffffa5` | cyan | `#a4ffff` |
| blue | `#d6acff` | magenta | `#ff92df` |

The pictures above are rendered from frames of the wallpaper and these colors, so you can see the pond, the terminal, the borders, and the palette before you install.

`promo/social.png` is 1200×630, for sharing the repo.

## Credits

- Omarchy theme: [Stephen Castel](https://github.com/nuhrds01-cmd)
- Pond artwork: Koi Pond by Dwite, MIT
- Dracula recolor: Koi Pond · Dracula by alexregii
- Palette: [Dracula Theme](https://draculatheme.com) by Zeno Rocha, MIT

[NOTICE](NOTICE) has the upstream license text. [LICENSE](LICENSE) is the packaging copyright, held by Stephen Castel.
