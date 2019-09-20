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
  * Add "Send messages as <your app name> Permission Scope.
  * Add "Access information about user’s public channels" Permission Scope.
```
Access information about user’s public channels
channels:read 
Send messages as user
chat:write:user
```
  * Add "Upload and modify files as user" Permission Scope.
```
Upload and modify files as user
files:write:user
```
  * Save.
  * Click on "Install App to Workspace".
  * You will need to authorize the app now.
  * Copy the OAuth Access Token.

You can now create your Workspace devices.  Just enter that OAuth token in the device dialog.

### Configure Notifications
  * The plugin will show under Type: Notification Actions.
  * Once added to a TRIGGER, SCHEDULE or ACTION GROUPS, click on Edit Action Settings...
  * The Channel drop down menu should be auto populated with channels in your team; select one.
  * Enter the message text in the Text field, following the formatting hints listed below the field. Formatting for Indigo and Slack is outlined.
  * To upload files, enter the filename(s) in the text field, comma separated.  Tilde expansion and variable/state substitution is enabled for this field.