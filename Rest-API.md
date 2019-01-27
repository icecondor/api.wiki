From the 'Device' menu on icecondor.com, create a new device then use 'Generate API Key' to get a device token.

POST https://api.icecondor.com/rest/activity/add?token=device_token

Payload is GEOJSON with extra steps https://github.com/icecondor/api/blob/master/rest.ts#L162