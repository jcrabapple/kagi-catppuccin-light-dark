# Kagi Light/Dark Theme (Catppuccin Latte / Nord)

![Screenshot](Screenshot%202024-12-24%20at%2010-38-52%20Kagi%20Search.png)

Copy and paste the contents of custom.css into the Custom CSS box in your Kagi appearance settings.

Set your theme colors in Kagi appearance settings to:
- Light: #eff1f5
- Dark: #2E3440

If you enjoy this theme and would like to buy me a coffee, you can do so via my [Kofi page](https://ko-fi.com/jcrabapple).

# Color Palettes

Your theme will change between light (**Catppuccin Latte**) and dark (**Nord**) based on your browser/system settings, and via the toggle in the Kagi sidebar. Dark (Nord) is the default.

## Catppuccin Latte Palette

| Color Name | Hex Code | Description |
|------------|----------|-------------|
| Rosewater  | #dc8a78  | Light pink-orange accent |
| Flamingo   | #dd7878  | Light pink accent |
| Pink       | #ea76cb  | Vibrant pink accent |
| Mauve      | #8839ef  | Purple accent |
| Red        | #d20f39  | Primary red |
| Maroon     | #e64553  | Dark red accent |
| Peach      | #fe640b  | Orange accent |
| Yellow     | #df8e1d  | Primary yellow |
| Green      | #40a02b  | Primary green |
| Teal       | #179299  | Blue-green accent |
| Sky        | #04a5e5  | Light blue accent |
| Sapphire   | #209fb5  | Blue accent |
| Blue       | #1e66f5  | Primary blue |
| Lavender   | #7287fd  | Light purple accent |
| Text       | #4c4f69  | Main text color |
| Subtext1   | #5c5f77  | Dimmed text/comments |
| Subtext0   | #6c6f85  | Dimmer text/comments |
| Overlay2   | #7c7f93  | Overlay highlights |
| Overlay1   | #8c8fa1  | Overlay and inactive elements |
| Overlay0   | #9ca0b0  | Faded overlay elements |
| Surface2   | #acb0be  | Surface highlights |
| Surface1   | #bcc0cc  | Light surface highlights |
| Surface0   | #ccd0da  | Surface colors |
| Base       | #eff1f5  | Base background |
| Mantle     | #e6e9ef  | Slightly darker background |
| Crust      | #dce0e8  | Darkest background |

## Nord Palette (dark)

Dark mode uses the official [Nord palette](https://www.nordtheme.com/docs/colors-and-palettes).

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
