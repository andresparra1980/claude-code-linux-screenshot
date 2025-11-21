# Claude Code Linux Screenshot Helper

Screenshot → save to file → copy path to clipboard for pasting into Claude Code terminal.

## Problem

Claude Code terminal doesn't support direct image pasting. Need workaround to reference screenshots.

## Solution

Take screenshot → auto-saves to `~/.tmp/clipboard/` → path copied to clipboard → paste path in Claude Code.

Auto-cleans screenshots >1 day old.

## Requirements

- Linux (GNOME)
- `gnome-screenshot` (must be installed: `sudo apt install gnome-screenshot`)
- `xsel` (clipboard)

_Note: Support for other Linux screenshot tools coming soon._

## Install

```bash
chmod +x screenshot-to-clipboard
cp screenshot-to-clipboard ~/.local/bin/
```

## Setup Keybinding

Recommended: `Shift+Ctrl+;` (avoids collision with default screenshot keybinding)

Via GUI:
```bash
gnome-control-center keyboard
```

Via CLI:
```bash
gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']"
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ name 'Screenshot to Claude'
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command "$HOME/.local/bin/screenshot-to-clipboard"
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ binding '<Shift><Ctrl>semicolon'
```

## Usage

1. Press `Shift+Ctrl+;`
2. Select area
3. Path copied to clipboard
4. Paste into Claude Code: `Can you analyze /home/user/.tmp/clipboard/screenshot_20251121_112345.png`

## License

MIT
