From the 'Device' menu on icecondor.com, create a new device then use 'Generate API Key' to get a `device token`. Use the device token in the url below.

### Overland iOS
Settings -> Receiver Endpoint

`https://api.icecondor.com/rest/activity/add?token=device_token`

### Owntracks Android
Menu -> Preferences -> Connection

Mode -> Private HTTP

Host -> `https://api.icecondor.com/rest/activity/add?token=device_token`

Recommended settings: Significant Changes Monitoring Mode, 200m trigger

### PhoneTrack (in development) f-droid only
https://f-droid.org/en/packages/net.eneiluj.nextcloud.phonetrack/

"Plus" Button -> New Custom Log Job

Title: `IceCondor`

Target Address: `https://api.icecondor.com/rest/activity/add?lat=%LAT&lon=%LON&alt=%ALT&acc=%ACC&timestamp=%TIMESTAMP&batt=%BATT&token=<TOKEN_HERE>`

Use POST Method: Checked

_Note: Any trailing `=` in the IceCondor API key should be removed when entered into the PhoneTrack dialog. The IceCondor API knows how to cope with this._