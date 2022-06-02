### Requirements
This plugin extends [Indigo](http://www.indigodomo.com) allowing it to send to and receive messages from a [Slack](https://slack.com) Workspace.

* These instructions are for Indigo 2022.X or later with support for Python3.
* The Indigo reflector is required.  Go to https://www.indigodomo.com/account/authorizations and create an API key.

Install the plugin.  Put the Reflector API key in the plugin config dialog.  Restart the plugin so it displays the Reflector URL in the Indigo log.  You will need this later in the setup.  Restart the plugin if you don't see it.

Create a Slack 2 device for each Workspace you want to send messages too.  To do that, you first need to configure the Workspace for the plugin.  Repeat this section for each Workspace you use.
  
#### Slack Website
  * Go to https://api.slack.com/apps. You will need to sign into the Workspace you'll use with Indigo.
  * Click "Create an App" from an app manifest.
  * Select your Workspace, click Next.
  * Copy the code from the block below into the manifest field.  Edit two fields in the manifest.  Look for the line labeled 'request_url' and enter the name of your Indigo reflector where <YOUR-REFLECTOR-NAME> appears, and the Reflector API Key where <YOUR-API-KEY> appears.

```
display_information:
  name: Indigo-Slack Plugin
features:
  bot_user:
    display_name: Indigo
    always_online: false
oauth_config:
  scopes:
    bot:
      - channels:join
      - channels:read
      - chat:write
      - files:write
      - channels:history
      - im:history
settings:
  event_subscriptions:
    request_url: https://<YOUR-REFLECTOR-NAME>.indigodomo.net/message/com.flyingdiver.indigoplugin.slack/webhook?api_key=<YOUR-API-KEY>
    bot_events:
      - message.channels
      - message.im
  org_deploy_enabled: false
  socket_mode_enabled: false
  token_rotation_enabled: false

```
  * Click "Next".
  * Click "Create".
  * Click "Install to Workspace" box, then click "Allow".
  * Click "OAuth & Permissions} on left, and copy/save the "Bot User OAuth Access Token" (starts with "xoxb-"). 
  * Click on "Event Subscriptions" in the left sidebar.
  * If the Request URL label does not show "verified", click the retry button.

#### Slack Workspace Setup
Your application needs to be added to the channels you want it to be able to post to.  Open your slack client for the Workspace you selected. 
* Select the channel you want the plugin to communicate with.
* Type '@Indigo' into the chat box at the bottom of the window.  You should get a pop-up indicating that the app is "Not in channel".  Hit return (maybe twice).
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