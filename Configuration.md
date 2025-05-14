# Configuration

This page explains the various configuration options for the HoYo Code Sender Discord Bot.

## Server Configuration

The bot stores the following configuration settings for each server:

### Notification Channels

- Each server can have one designated channel for code notifications
- Set using the `/setup` command with the `channel` option
- Verify channel status with `/checkchannels` command

### Notification Roles

- Separate roles can be configured for each supported game:
  - Genshin Impact role
  - Honkai: Star Rail role
  - Zenless Zone Zero role
- Set using the `/setup` command with the respective role options
- These roles will be @mentioned when new codes are available

### Language Settings

- Available languages: English (default), Vietnamese, Japanese
- Set using the `/setlang` command
- Affects all bot messages and notifications

### Game Preferences

- Select which games you want to receive codes for
- Set using the `/favgames` command
- Options: Genshin Impact, Honkai: Star Rail, Zenless Zone Zero

### Auto-send Feature

- Controls whether the bot automatically sends new codes
- Toggle with the `/toggleautosend` command
- Options: `enable` or `disable`

## Advanced Configuration

### Environment Variables

If you're self-hosting the bot, you'll need to set up the following environment variables in a `.env` file:

```
DISCORD_TOKEN=your_discord_bot_token
MONGODB_URI=your_mongodb_connection_string
CLIENT_ID=your_discord_client_id
OWNER_ID=your_id_in_discord
```

### Data Management

- Use `/deletesetup` to remove all server configuration data
- Data is automatically removed 30 days after the bot is removed from a server

## Troubleshooting

If you're experiencing issues with your configuration:

1. Use `/checkchannels` to verify channel permissions
2. Ensure the bot has the necessary permissions in your server
3. Try running `/demoautosend` to test the notification system
4. If problems persist, see the [Troubleshooting](Troubleshooting) page
