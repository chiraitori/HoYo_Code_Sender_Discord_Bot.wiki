# Commands

This page lists all available commands for the HoYo Code Sender Discord Bot, along with their descriptions and required permissions.

## Admin Commands

These commands require administrator permissions in your Discord server:

| Command | Description | Options |
|---------|-------------|---------|
| `/setup` | Configure notification channels and roles | `genshin_role`, `hsr_role`, `zzz_role`, `channel` |
| `/redeem` | Manually send redemption codes | `game`, `code1`, `code2`, `code3`, `message` |
| `/demoautosend` | Send demo codes to test the notification system | None |
| `/toggleautosend` | Enable or disable automatic code notifications | `status` (`enable`/`disable`) |
| `/favgames` | Set which game codes you want to receive | `genshin`, `hsr`, `zzz` |
| `/setlang` | Set the bot language for this server | `language` (`English`/`Vietnamese`/`Japanese`) |
| `/checkchannels` | Check and validate notification channels | None |
| `/deletesetup` | Delete all bot configuration for this server | None |

## User Commands

These commands can be used by any member of your Discord server:

| Command | Description | Options |
|---------|-------------|---------|
| `/listcodes` | List all active codes for a selected game | `game` (`genshin`/`hsr`/`zzz`) |
| `/help` | Shows how to setup the bot and provides usage tips | None |
| `/about` | Show information about the bot | None |
| `/vote` | Get information about voting for the bot on Top.gg | None |

## Command Details

### Setup Command

The `/setup` command configures the notification roles and channels:

- `genshin_role` - Role to mention for Genshin Impact codes
- `hsr_role` - Role to mention for Honkai: Star Rail codes
- `zzz_role` - Role to mention for Zenless Zone Zero codes
- `channel` - Channel where the codes will be sent

### List Codes Command

The `/listcodes` command lists all active codes for a selected game:

- `game` - Select the game (`genshin`, `hsr`, or `zzz`)

### Toggle Auto-send Command

The `/toggleautosend` command enables or disables the automatic code sending feature:

- `status` - Choose `enable` or `disable`
