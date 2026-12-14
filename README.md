# Kagi Nord Light/Dark Theme

![Screenshot](Screenshot%202024-12-24%20at%2010-38-52%20Kagi%20Search.png)

Copy and paste the contents of custom.css into the Custom CSS box in your Kagi appearance settings.

Set your theme colors in Kagi appearance settings to:
- Light: #ECEFF4
- Dark: #2E3440

If you enjoy this theme and would like to buy me a coffee, you can do so via my [Kofi page](https://ko-fi.com/jcrabapple).

# Color Palettes

Your theme will change between light (**Nord light**) and dark (**Nord**) based on your browser/system settings, and via the toggle in the Kagi sidebar. Dark (Nord) is the default.

## Nord Light Palette (light)

Light mode is a light variant built only from the official [Nord palette](https://www.nordtheme.com/docs/colors-and-palettes): Snow Storm for backgrounds, Polar Night for text, Frost/Aurora for accents (see Credits below).

| Variable | Hex | Nord | Used for |
|----------|-----|------|----------|
| base | #ECEFF4 | nord6 | Page background |
| mantle | #E5E9F0 | nord5 | Raised background |
| crust | #D8DEE9 | nord4 | Header / title bar |
| surface0 | #E5E9F0 | nord5 | Surfaces |
| surface1 | #D8DEE9 | nord4 | Panels, selection |
| surface2 | #D8DEE9 | nord4 | Lines, separators |
| overlay0 | #D8DEE9 | nord4 | Subtle overlay |
| overlay1 | #4C566A | nord3 | Overlay |
| overlay2 | #434C5E | nord2 | Dimmed overlay |
| text | #2E3440 | nord0 | Base text |
| subtext1 | #3B4252 | nord1 | Dimmed text |
| subtext0 | #4C566A | nord3 | Comments |
| teal | #8FBCBB | nord7 | Accent |
| sky | #88C0D0 | nord8 | Accent |
| sapphire | #81A1C1 | nord9 | Accent |
| blue | #5E81AC | nord10 | Links / primary accent |
| red / maroon / flamingo | #BF616A | nord11 | Errors |
| peach | #D08770 | nord12 | Orange accent |
| yellow | #EBCB8B | nord13 | Yellow accent |
| green | #A3BE8C | nord14 | Success accent |
| pink / mauve / lavender / rosewater | #B48EAD | nord15 | Purple accents |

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
- Both palettes use the official [Nord palette](https://www.nordtheme.com/docs/colors-and-palettes) (nordtheme.com): dark mode maps Kagi's variables directly onto Polar Night / Snow Storm / Frost / Aurora, and light mode ("Nord light") is a light variant built from the same Snow Storm / Polar Night / Frost / Aurora colors.
