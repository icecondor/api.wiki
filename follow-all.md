Follow these steps to get location updates from all icecondor users who have friended you.

Open a websocket connection to `wss://api.icecondor.com/v2`

Use a web site login email to grab the browser_key value to authenticate with the API.

```
{"id":"0","method":"auth.session","params":{"device_key":"browser_key-123456789..."}}
{"id":"1","method":"stream.follow","params":{"type":"location","follow":true}}
```

For each friend on your list, the most recent point will be sent immediately. For as long as the websocket is held open, new updates will be delivered immediately.

