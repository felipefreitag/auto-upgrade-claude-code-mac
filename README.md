# Auto Upgrade Claude Code (macOS)

A macOS Launch Agent that automatically runs `brew update && brew upgrade claude-code` every day at 7am.

## Setup

1. Copy the plist to your Launch Agents directory:

```bash
cp com.user.brew-upgrade-claude.plist ~/Library/LaunchAgents/
```

2. Load the agent:

```bash
launchctl load ~/Library/LaunchAgents/com.user.brew-upgrade-claude.plist
```

## Customizing the schedule

Edit the `Hour` value in the plist to change when it runs (uses 24-hour local time):

```xml
<key>Hour</key>
<integer>7</integer>
```

## Uninstall

```bash
launchctl unload ~/Library/LaunchAgents/com.user.brew-upgrade-claude.plist
rm ~/Library/LaunchAgents/com.user.brew-upgrade-claude.plist
```

## Notes

- Requires [Homebrew](https://brew.sh) with `claude-code` installed via `brew install claude-code`
- Assumes Homebrew is installed at `/opt/homebrew` (Apple Silicon default). For Intel Macs, update the paths to `/usr/local/bin/brew`
