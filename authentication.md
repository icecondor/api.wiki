# Registration

Locations are created per-device. A device has a token that allows a client to write new entries. Creating a token is a matter of giving a device id, receiving an email token, and hashing the two to create a device key. In the conversation below, fill in the device_id with any unique string starting with device-, and your email.


```
$ ./wscat wss://api.icecondor.com/v2
connected to wss://api.icecondor.com/v2
{"id":"018835a2","method":"hello","params":{"name":"mx.icecondor.com","version":"2-0317ba0"}}
{ "id": "0", "method": "auth.email", "params" : { "email": "icecondor@docs.example", "device_id": "device-2017
jul10-sample" }}
{"id":"0","result":{"status":"OK"}}

```
Look in your inbox for subject "IceCondor Phone Activation Link"
```
https://icecondor.com/auth/device_key-f80cce20-6680-11e7-b663-0b1c838574f1
```
hash the device id with the device key url fragment to get the actual device key.


# Authentication

