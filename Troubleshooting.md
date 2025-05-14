# Troubleshooting

This page provides solutions to common problems you might encounter with the HoYo Code Sender Discord Bot.

## Bot Not Responding to Commands

If the bot is not responding to slash commands:

1. **Check Bot Status**: Make sure the bot is online in your server's member list
2. **Verify Permissions**: Ensure the bot has the "Use Application Commands" permission
3. **Discord Issues**: Sometimes Discord's command system experiences delays - wait a few minutes and try again
4. **Bot Overload**: During high traffic periods, the bot might respond slower than usual

## Notification Issues

If you're not receiving code notifications:

1. **Check Auto-send Setting**: Verify auto-send is enabled with `/toggleautosend`
2. **Verify Channel Setup**: Use `/checkchannels` to validate your notification channel configuration
3. **Check Role Configuration**: Ensure roles are properly set up with the `/setup` command
4. **Check Game Selection**: Make sure you've selected the games you want notifications for with `/favgames`
5. **Test with Demo**: Try `/demoautosend` to test if notifications are working

## Permission Errors

If you're getting permission errors:

1. **Bot Permissions**: Ensure the bot has these permissions in the notification channel:
   - View Channel
   - Send Messages
   - Embed Links
   - Mention @everyone, @here, and All Roles
2. **User Permissions**: Admin commands require the "Administrator" permission
3. **Role Hierarchy**: Make sure the bot's role is above any role it needs to mention in the server hierarchy

## Command Usage Errors

For errors when using commands:

1. **Check Command Syntax**: Make sure you're providing all required options
2. **Invalid Options**: Ensure you're selecting valid options from the dropdowns
3. **Server Limit**: If you're setting up too many servers, you may hit rate limits

## Data Not Saving

If your settings aren't being saved:

1. **Database Issues**: The bot might be experiencing database connectivity issues
2. **Try Again Later**: Wait a few minutes and try setting up again
3. **Clear and Reset**: Try using `/deletesetup` and then set up the bot again

## Language Issues

For problems with language settings:

1. **Supported Languages**: Only English, Vietnamese, and Japanese are currently supported
2. **Reset Language**: Try setting the language again with `/setlang`
3. **Partial Translation**: Some parts of the API response may not be fully translated yet

## Still Having Problems?

If you're still experiencing issues:

1. Join our [Discord support server](https://dsc.gg/chiraitori-support)
2. Create an issue on our [GitHub repository](https://github.com/chiraitori/HoYo_Code_Sender_Discord_Bot/issues)
3. Email us at [mail@chiraitori.io.vn](mailto:mail@chiraitori.io.vn)

## Security Issues

**IMPORTANT:** If you believe you've found a security vulnerability, please DO NOT report it as a public issue. Instead:

1. Read our [Security Policy](https://github.com/chiraitori/HoYo_Code_Sender_Discord_Bot/blob/main/SECURITY.md)
2. Report security vulnerabilities to [mail@chiraitori.io.vn](mailto:mail@chiraitori.io.vn)
3. Or contact the bot owner privately through our Discord server
