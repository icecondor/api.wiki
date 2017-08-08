Follow these steps to get location updates from all icecondor users who have friended you.

Use the web site to request a login email. Copy the url from the big red button in the email.

```
From: system@icecondor.com
Subject: IceCondor Login Button

https://icecondor.com/auth/browser_key-12345678....
```

Open a websocket connection to the API endpoint, and use the auth.sesion and stream.follow methods to create a stream of location updates from all friends.

```
$ ./wsscat wss://api.icecondor.com/v2
{"id":"0","method":"auth.session","params":{"device_key":"browser_key-123456789..."}}
{"id":"1","method":"stream.follow","params":{"type":"location","follow":true}}
```

For each friend on your list, the most recent point will be sent immediately. For as long as the websocket is held open, new updates will be delivered as they are received.

