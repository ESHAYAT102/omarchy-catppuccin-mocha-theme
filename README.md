# Catppuccin Mocha for Omarchy

This theme owns its Hyprland blur, window rounding, and Quickshell rounding
through `hyprland.lua` and `shell.toml`.

Omarchy treats a theme directory containing `.git` as an untrusted installed
theme and deliberately excludes `*.lua` files when applying it. Keep the
checkout outside `~/.config/omarchy/themes` and expose it there as a symlink.

For a fresh install:

```bash
checkout="$HOME/.local/share/omarchy/themes/catppuccin-mocha"
theme="$HOME/.config/omarchy/themes/catppuccin-mocha"
mkdir -p "$(dirname "$checkout")" "$(dirname "$theme")" &&
  git clone https://github.com/ESHAYAT102/omarchy-catppuccin-mocha-theme.git "$checkout" &&
  ln -sT "$checkout" "$theme" &&
  omarchy theme set "Catppuccin Mocha"
```

If `~/.config/omarchy/themes/catppuccin-mocha` is already a regular checkout, move
it into the user-owned location instead. This keeps its local changes:

```bash
checkout="$HOME/.local/share/omarchy/themes/catppuccin-mocha"
theme="$HOME/.config/omarchy/themes/catppuccin-mocha"
if [[ -d "$theme/.git" && ! -L "$theme" && ! -e "$checkout" && ! -L "$checkout" ]]; then
  mkdir -p "$(dirname "$checkout")" &&
    mv -T "$theme" "$checkout" &&
    ln -sT "$checkout" "$theme" &&
    omarchy theme set "Catppuccin Mocha"
fi
```

The symlink marks the checkout as user-owned, so Omarchy applies `hyprland.lua`
along with the rest of the theme.
