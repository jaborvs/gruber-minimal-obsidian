# Gruber Minimal

A flat, square, monospace dark theme for [Obsidian](https://obsidian.md) on the [Gruber Darker](https://github.com/blazkowolf/gruber-darker.nvim) palette. It is meant to sit next to a Gruber Darker terminal and editor without standing out.

- No shadows and no rounded corners. Borders are 1 px lines.
- JetBrainsMono Nerd Font for the text and the interface, with the system monospace font as fallback.
- Note background `#181818`, sidebars `#101010`, yellow accent `#ffdd33`.
- Headings: H1 and H2 yellow, H3 and H4 niagara, the rest quartz. Headings are smaller than in the default theme.
- Inline code green, table headers yellow, links niagara.
- Code blocks use the Neovim syntax colours: keywords yellow, strings green, functions niagara, comments brown.

Only the dark mode is styled. In light mode you get Obsidian's default colours.

## Install

Until the theme is in the community list, install it by hand in each vault:

```sh
vault=~/path/to/vault
mkdir -p "$vault/.obsidian/themes/Gruber Minimal"
for f in theme.css manifest.json; do
  curl -fsSL "https://raw.githubusercontent.com/jaborvs/gruber-minimal-obsidian/main/$f" \
    -o "$vault/.obsidian/themes/Gruber Minimal/$f"
done
```

Then open **Settings -> Appearance -> Themes**, pick **Gruber Minimal**, and set the base colour scheme to dark.

## Related

- [gruber-darker-foot](https://github.com/jaborvs/gruber-darker-foot): the same palette for the foot terminal.
- [gruber-darker-omp](https://github.com/jaborvs/gruber-darker-omp): the same palette for the omp coding agent.
- [gruber-darker-sway](https://github.com/jaborvs/gruber-darker-sway): the same palette for sway window borders and the swaybar.
- [gruber-darker-waybar](https://github.com/jaborvs/gruber-darker-waybar): the same palette for Waybar.
- [gruber-darker-mako](https://github.com/jaborvs/gruber-darker-mako): the same palette for mako notifications.
- [gruber-darker-rofi](https://github.com/jaborvs/gruber-darker-rofi): the same palette for the rofi launcher.
- [gruber-darker-swaylock](https://github.com/jaborvs/gruber-darker-swaylock): the same palette for the swaylock-effects lock screen.
- [gruber-darker-minimal](https://github.com/jaborvs/gruber-darker-minimal): the same palette for the minimal zsh prompt.

## Credits

The palette comes from [blazkowolf/gruber-darker.nvim](https://github.com/blazkowolf/gruber-darker.nvim), based on the Emacs theme by Jason Blevins and its update by rexim. MIT licence.
