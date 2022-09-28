# Configuration

## Obtaining an access token
Access tokens are the keys to the Slack platform. An access token ties together the scopes and permissions an app has obtained, allowing it to read, write, and interact. You can read more about access tokens (Authentication tokens) in Slack [here](https://api.slack.com/authentication/token-types).

This plugin requires a bot token, a type of access token, with the following scopes:
* [chat:write](https://api.slack.com/scopes/chat:write)
* [files:write](https://api.slack.com/scopes/files:write)

You can find a guide on creating Slack apps with bot tokens [here](https://api.slack.com/authentication/basics).

<br>

## Setting the token
One of the most important files in your WordPress installation is `wp-config.php`, WordPress' configuration file.

Once you have obtained a bot token with the required scopes, you will need to add the following line of code to your WordPress' configuration file.

`
define( 'CARINGKITSFORKIDS_SLACK_CONNECTOR_TOKEN', 'xoxb-xxxxxxxxxxxxx-xxxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxx' );
`

_Replace ‘xoxb-xxxxxxxxxxxxx-xxxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxx’, with the bot token you have obtained from Slack._

_Bot token strings begin with `xoxb-`_
