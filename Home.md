## Summary
This plugin extends [Indigo](http://www.indigodomo.com) allowing it to send messages to [Slack](https://slack.com).

Create a Slack 2 device for each Workspace you want to send messages too.  To do that, you first need to obtain an OAuth Token for that Workspace.
  
#### Slack Website
  * Go to https://api.slack.com/apps
  * Click "Create New App".
  * Enter a name for your app (like "Indigo Plugin").
  * Select the Workspace you will be sending messages too.
  * Click "Create App".
  * Scroll down past the "App Credentials" section to "App-Level Tokens"
  * Click on "Generate Token and Scopes"
  * Name this "AppToken". Click "Add Scope" and add "connections.write". Click "Generate".
  * Save the token (starts with "xapp-" so you can add it to the plugin configuration later.  Click "Done".
  * Scroll back up the page, then click on "Socket Mode" in the left sidebar.  Click the slider to "Enable Socket Mode".
  * Click on "OAuth & Permissions" in the left sidebar.
  * You need the following "Bot Token Scopes":
`channels:join`
`channels:read`
`chat:write`
`files:write`
  * Top of page, click on "Install App to Workspace".
  * You will need to authorize the app now.
  * Copy the "Bot User OAuth Access Token" (starts with "xoxb-").

You can now create your Workspace devices.  Just enter that App Token and Bot Token in the device configuration dialog.

### Configure Notifications
  * The plugin will show under Type: Notification Actions.
  * Once added to a TRIGGER, SCHEDULE or ACTION GROUPS, click on Edit Action Settings...
  * The Channel drop down menu should be auto populated with channels in your team; select one.
  * Enter the message text in the Text field, following the formatting hints listed below the field. Formatting for Indigo and Slack is outlined.
  * To upload files, enter the filename(s) in the text field, comma separated.  Tilde expansion and variable/state substitution is enabled for this field.