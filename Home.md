## Summary
This plugin extends [Indigo](http://www.indigodomo.com) allowing it to send messages to [Slack](https://slack.com).

Create a Slack 2 device for each Workspace you want to send messages too.  To do that, you first need to obtain an OAuth Token for that Workspace.
  
#### Slack Website
  * Go to [(https://api.slack.com/apps)]
  * Click "Create an App".
  * Enter a name for your app (like "Indigo Plugin").
  * Select the Workspace you will be sending messages too.
  * Click "Create App".
  * Click on "OAuth & Permissions" on left sidebar.
  * Add "Send messages as <your app name> Permission Scope.
  * Add "Access information about user’s public channels" Permission Scope.
  * Save.
  * Click on "Install App to Workspace".
  * You will need to authorize the app now.
  * Copy the OAuth Access Token.

You can now create your Workspace devices.  Just enter that OAuth token in the device dialog.
### Configure Notifications
  * The plugin will show under Type: Notification Actions under Actions as Slack Notify.
  * Once added to a TRIGGER, SCHEDULE or ACTION GROUPS, click on Edit Action Settings...
  * ... wait a second or two ... or three
  * The Channel drop down menu should be auto populated with channels in your team; select one.
  * Alternately send a [Direct Message](https://slack.zendesk.com/hc/en-us/articles/202009646-Using-channel-group-everyone) by entering text in the Direct Message field.
  * Enter the message text in the Text field, following the formatting hints listed below the field. Formatting for Indigo and Slack is outlined.
  * Optional: Enter a username to be posted as. If blank, the plugin will use your username and post as a bot.
  * Optional: Enter a name of an [emoji](http://www.emoji-cheat-sheet.com) to be posted with the message. Or use [Custom Emoji](https://my.slack.com/customize/emoji). If nothing is entered the default is a Slack emoji.
  * Optional: Enter the URL to a publically sharable URL for an image file that will be displayed inside a message attachment. Slack currently supports the following formats: GIF, JPEG, PNG, and BMP.
  * Optional: Enter the file path to a local file to upload to Slack.

## Back-end info
* The plugin uses the Slack incoming webhook integration [API](https://api.slack.com/incoming-webhooks).
* The plugin will attempt to get your user information from Slack to fill in the channels available in your team and to retrieve your username. Turning on debugging mode will expose your Slack user credentials (including ID, username, user icon, user color, real name, status and email address) in the Indigo log.
* The plugin will attempt to get your [gravatar](http://gravatar.com) using your Slack email address if a Slack icon does not exist.

## Dependencies
Indigo 7 plugins (the IOM and SDK) use Python 2.7, Indigo 6 uses Python 2.5

## Plugin ID
To programmatically restart the plugin, the Plugin ID is: com.bot.indigoplugin.slack

## Uninstall
Remove “/Library/Application Support/Perceptive Automation/Indigo 7/Plugins/Slack.indigoPlugin” (or check in the Disabled Plugins folder if disabled) and restart the Indigo Server

## GitHub Gist
For a simple python script version: [indigotoslack](https://gist.github.com/achterberg/cbd46bc3b9cdb391eed7)