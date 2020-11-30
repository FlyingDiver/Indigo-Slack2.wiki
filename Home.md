## Summary
This plugin extends [Indigo](http://www.indigodomo.com) allowing it to send messages to [Slack](https://slack.com).

Create a Slack 2 device for each Workspace you want to send messages too.  To do that, you first need to obtain an OAuth Token for that Workspace.
  
#### Slack Website
  * Go to https://api.slack.com/apps
  * Click "Create an App".
  * Enter a name for your app (like "Indigo Plugin").
  * Select the Workspace you will be sending messages too.
  * Click "Create App".
  * Click on "OAuth & Permissions" on left sidebar.
  * You need the following User Token Scopes:
`channels:read`
`chat:write`
`files:write`
  * Click on "Install App to Workspace".
  * You will need to authorize the app now.
  * Copy the OAuth Access Token (starts with "xoxp-").

You can now create your Workspace devices.  Just enter that OAuth token in the device dialog.

### Configure Notifications
  * The plugin will show under Type: Notification Actions.
  * Once added to a TRIGGER, SCHEDULE or ACTION GROUPS, click on Edit Action Settings...
  * The Channel drop down menu should be auto populated with channels in your team; select one.
  * Enter the message text in the Text field, following the formatting hints listed below the field. Formatting for Indigo and Slack is outlined.
  * To upload files, enter the filename(s) in the text field, comma separated.  Tilde expansion and variable/state substitution is enabled for this field.