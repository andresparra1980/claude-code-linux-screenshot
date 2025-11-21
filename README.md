# Claude Code Linux Screenshot Helper

Screenshot → save to file → copy path to clipboard for pasting into Claude Code terminal.

## Problem

Claude Code terminal doesn't support direct image pasting. Need workaround to reference screenshots.

## How This Was Born

Pasting images into Claude Code is impossible. Frustrating AF when you want to show Claude a screenshot.

I asked Claude to solve it. It overthought everything and failed miserably.

So I told it to grow a pair and just use `gnome-screenshot` - make a simple script that:
1. Runs gnome-screenshot
2. Saves result to tmp directory
3. Copies the file path to clipboard

Claude finally delivered. This script is the result.

## Solution

Take screenshot → auto-saves to `~/.tmp/clipboard/` → path copied to clipboard → paste path in Claude Code.

Auto-cleans screenshots >1 day old.

## Requirements

- Linux (GNOME)
- `gnome-screenshot` (must be installed: `sudo apt install gnome-screenshot`)
- `xsel` (clipboard)

_Note: Support for other Linux screenshot tools coming soon ... or not, just ask you fav ai agent_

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

Settings → Keyboard → Custom Shortcuts → Add:
- Name: `Screenshots ClaudeCode`
- Command: `.local/bin/screenshot-to-clipboard`
- Shortcut: `Shift+Ctrl+;`

![GNOME Settings Configuration](docs/gnome-settings.png)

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
4. Paste into Claude Code:

![Usage Example](docs/usage-example.png)

## License

MIT
