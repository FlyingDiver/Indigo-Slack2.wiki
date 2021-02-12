### Requirements
This plugin extends [Indigo](http://www.indigodomo.com) allowing it to send messages to [Slack](https://slack.com).

* This is version 2.+ of the Slack 2 plugin, which uses the current slack_sdk package instead of the older slackclient package.  The SDK requires Python 3, which this plugin supports by running the Python3 code in a separate process which communicates with the Python2 plugin.
* These instructions assume you're running a version of macOS that supports Python3 natively (Catalina or later).  Running an older version of macOS with Python3 installed separately will probably work, but has not been tested.  The plugin assumes that there is a Python 3.8 (or later) binary at /usr/bin/python3.
* For the Apple installed Python3 (Catalina or later) you must install and RUN Xcode to get the latest Python components.  Just installing is not enough, Xcode must be started so you get the "Install additional components" prompt.
* Additional Python packages will need to be installed:

```
sudo /usr/bin/pip3 install slack-sdk
sudo /usr/bin/pip3 install aiohttp
sudo /usr/bin/pip3 install aiofiles
```  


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
  * Click on "Event Subscriptions" in the left sidebar.
  * Click the slider to "Enable Events".
  * You need the following "Bot User Events":
`message.channels`
`message.im`
  * Click on "Save Changes".

You can now create your Workspace devices.  Just enter that App Token and Bot Token in the device configuration dialog.  If the plugin is configured correctly, you should see messages in your Indigo log for "Clients Created", "Listener Added", "Socket Connected" and "Conversation List Updated".

#### Slack Workspace Setup
Your application needs to be added to the channels you want it to be able to post to.  Open your slack client for the Workspace you selected.  If the plugin was successful connecting to Slack, it should appear in the "Apps" list at the bottom of the left sidebar.
* Select the channel you want the plugin to send messages to.
* Right click the App name and "Copy name".
* Paste name into the chat box at the bottom of the window.  You should get a pop-up indicating that the app is "Not in channel".  Hit return (maybe twice).
* Click the "Invite to Channel" button.
* Repeat as needed for other channels.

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