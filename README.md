# Kagi Nord Light/Dark Theme

![Screenshot](Screenshot%202024-12-24%20at%2010-38-52%20Kagi%20Search.png)

Copy and paste the contents of custom.css into the Custom CSS box in your Kagi appearance settings.

Set your theme colors in Kagi appearance settings to:
- Light: #E5E9F0
- Dark: #2E3440

If you enjoy this theme and would like to buy me a coffee, you can do so via my [Kofi page](https://ko-fi.com/jcrabapple).

# Color Palettes

Your theme will change between light (**Nord light**) and dark (**Nord**) based on your browser/system settings, and via the toggle in the Kagi sidebar. Dark (Nord) is the default.

## Nord Light Palette (light)

Light mode uses the Nord light palette — light-variant values taken from the [Foxberry palette spec](https://github.com/miskiewiczm/foxberry/blob/main/docs/PALETTE.md) (see Credits below).

| Variable | Hex | Used for |
|----------|-----|----------|
| base | #E5E9F0 | Page background |
| mantle | #EFF2F6 | Raised background |
| crust | #D1D6E0 | Header / title bar |
| surface0 | #DFE3EA | Surfaces |
| surface1 | #D8DEE9 | Panels, selection |
| surface2 | #C9D0DC | Lines, separators |
| overlay0 | #D1D6E0 | Overlay |
| overlay1 | #C9D0DC | Overlay, inactive elements |
| overlay2 | #8E97A8 | Dimmed overlay |
| text | #3B4252 | Base text |
| subtext1 | #4C566A | Dimmed text |
| subtext0 | #6A7488 | Comments |
| teal | #36816F | Accent (nord7) |
| sky | #287F92 | Accent (nord8) |
| blue | #5374B3 | Links / primary accent (nord9) |
| sapphire | #3F79A8 | Deep accent (nord10) |
| red / maroon | #BE525A | Errors (nord11) |
| flamingo | #DA656D | Bright red (nord11) |
| peach | #B15E37 | Orange (nord12) |
| yellow | #967044 | Bronze (nord13) |
| green | #4E8044 | Success (nord14) |
| mauve | #986393 | Purple (nord15) |
| pink | #B077AB | Bright purple (nord15) |
| lavender / rosewater | #CAB0C6 | Pale purple (nord15) |

## Nord Palette (dark)

Dark mode uses the official [Nord palette](https://www.nordtheme.com/docs/colors-and-palettes) (see Credits below).

### Polar Night
| Color | Hex | Used for |
|-------|-----|----------|
| nord0 | #2E3440 | Base background |
| nord1 | #3B4252 | Mantle / surface0 / overlay0 |
| nord2 | #434C5E | Crust / surface1 / overlay1 |
| nord3 | #4C566A | Surface2 / overlay2 |

### Snow Storm
| Color | Hex | Used for |
|-------|-----|----------|
| nord4 | #D8DEE9 | Subtext0 |
| nord5 | #E5E9F0 | Subtext1 |
| nord6 | #ECEFF4 | Text |

### Frost
| Color | Hex | Used for |
|-------|-----|----------|
| nord7 | #8FBCBB | Teal |
| nord8 | #88C0D0 | Sky |
| nord9 | #81A1C1 | Blue (links / primary accent) |
| nord10 | #5E81AC | Sapphire |

### Aurora
| Color | Hex | Used for |
|-------|-----|----------|
| nord11 | #BF616A | Red / maroon / flamingo |
| nord12 | #D08770 | Peach (orange) |
| nord13 | #EBCB8B | Yellow |
| nord14 | #A3BE8C | Green |
| nord15 | #B48EAD | Pink / mauve / lavender / rosewater |

# Fonts

If you'd like to change the font, add the following CSS and include the name of your desired font:

```
body {
    font-family: Arial, sans-serif !important;
}
```

For example, I like to use the Poppins font:

```
body {
    font-family: Poppins sans-serif !important;
}

```

# Underlined Search Result Titles

If you'd like to add back the underlining of the titles in search results, remove or comment out the following lines:

```
/* OPTIONAL disable underline on title links in search result */
.__sri-title .__sri_title_link {
  border-bottom: none;
}
```

So it would look like this:

```
/* OPTIONAL disable underline on title links in search result */
/* .__sri-title .__sri_title_link {
  border-bottom: none;
} */
```

# Credits

- Based on the original custom Kagi theme by [jcrabapple](https://github.com/jcrabapple) — see the upstream repo [`jcrabapple/kagi_nord_light-dark`](https://github.com/jcrabapple/kagi_nord_light-dark). If you enjoy this theme, consider supporting the original author via their [Kofi page](https://ko-fi.com/jcrabapple).
- Dark palette: [Nord](https://www.nordtheme.com/docs/colors-and-palettes) (nordtheme.com).
- Light palette ("Nord light"): light-variant values from [Foxberry](https://github.com/miskiewiczm/foxberry) by [miskiewiczm](https://github.com/miskiewiczm), per its [palette specification](https://github.com/miskiewiczm/foxberry/blob/main/docs/PALETTE.md).
