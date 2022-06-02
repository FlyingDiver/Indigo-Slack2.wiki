### Requirements
This plugin extends [Indigo](http://www.indigodomo.com) allowing it to send to and receive messages from a [Slack](https://slack.com) Workspace.

* These instructions are for Indigo 2022.X or later with support for Python3.
* The Indigo reflector is required.  Go to https://www.indigodomo.com/account/authorizations and create an API key.

Install the plugin.  Put the Reflector API key in the plugin config dialog.  Restart the plugin so it displays the Reflector URL in the Indigo log.  You will need this later in the setup.  Restart the plugin if you don't see it.

Create a Slack 2 device for each Workspace you want to send messages too.  To do that, you first need to configure the Workspace for the plugin.  Repeat this section for each Workspace you use.
  
#### Slack Website
  * Go to https://api.slack.com/apps. You will need to sign into the Workspace you'll use with Indigo.
  * Click "Create an App", from scratch.
  * Enter a name for your app (like "Indigo Plugin").
  * Select your Workspace.
  * Click "Create App".
  * Click on "OAuth & Permissions" in the left sidebar.
  * Scroll down to the "Scopes" section, then "Bot Token Scopes".
  * You need the following "OAuth Scopes":
`channels:join`
`channels:read`
`chat:write`
`files:write`
  * Above the Scopes section, click on "Install App to Workspace".  Select the appropriate Workspace.
  * Save the Bot User OAuth Token (starts with xoxb-), this will be put into the Indigo device configuration dialog.
  * Click on "Event Subscriptions" in the left sidebar.  Click the slider to "Enable Events".
  * You will need to authorize the app now.
  * Copy the "Bot User OAuth Access Token" (starts with "xoxb-").
  * Click on "Event Subscriptions" in the left sidebar.
  * Click the slider to "Enable Events".
  * Copy the Reflector URL from the Indigo log into the "Request URL" box.  If you have done this correctly, you will get a green "Verified √" mark.  You might need to retry once.
  * Subscribe to the following "Bot Events":
`message.channels`
`message.im`
  * Click on "Save Changes".
  * Go back to "Install App" in the left sidebar and then reinstall the app to the workspace.


#### Slack Workspace Setup
Your application needs to be added to the channels you want it to be able to post to.  Open your slack client for the Workspace you selected.  If the plugin was successful connecting to Slack, it should appear in the "Apps" list at the bottom of the left sidebar.
* Right click the App name and "Copy name".
* Select the channel you want the plugin to communicate with.
* Paste name into the chat box at the bottom of the window.  You should get a pop-up indicating that the app is "Not in channel".  Hit return (maybe twice).
* Click the "Invite to Channel" button.
* Repeat as needed for other channels.

You can now create your Workspace devices.  Just enter that Bot Token you saved (start with xoxb-) in the device configuration dialog.  If the plugin is configured correctly, you should see messages in your Indigo log for each Workspace you connect to.

You can now configure Indigo actions to send messages to Slack channels.

### Configure Notifications
  * The plugin will show under Type: Notification Actions.
  * Once added to a TRIGGER, SCHEDULE or ACTION GROUPS, click on Edit Action Settings...
  * The Channel drop down menu should be auto populated with channels in your team; select one.
  * Enter the message text in the Text field, following the formatting hints listed below the field. Formatting for Indigo and Slack is outlined.
  * To upload files, enter the filename(s) in the text field, comma separated.  Tilde expansion and variable/state substitution is enabled for this field.

### Triggering on Slack messages
* "Slack 2 Events" is available in the Event Type list. Currently there is only the "Message Event".
* Select the Slack Account (Workspace) from your configured Slack devices.
* Select the channel to monitor.
Your Event will trigger when any messages are posted to that channel. The text of the message is available in the 'last_event_text' state of the Slack device.