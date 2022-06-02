### Requirements
This plugin extends [Indigo](http://www.indigodomo.com) allowing it to send to and receive messages from a [Slack](https://slack.com) Workspace.

* These instructions are for Indigo 2022.X or later with support for Python3.
* The Indigo reflector is required.  Go to https://www.indigodomo.com/account/authorizations and create an API key.

### Setup

The easiest way to configure your Slack workspace is using an [App Manifest](https://github.com/FlyingDiver/Indigo-Slack2/wiki/Setup-using-an-App-Manifest).

Setup can also be done [Manually](https://github.com/FlyingDiver/Indigo-Slack2/wiki/Manual-Setup).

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