From the 'Device' menu on icecondor.com, create a new device then use 'Generate API Key' to get a `device token`. Use the device token in the url below.

### Overland iOS
Settings -> Receiver Endpoint

`https://api.icecondor.com/rest/activity/add?token=device_token`

### Owntracks Android
Menu -> Preferences -> Connection

Mode -> Private HTTP

Host -> `https://api.icecondor.com/rest/activity/add?token=device_token`

Recommended settings: Significant Changes Monitoring Mode, 200m trigger
