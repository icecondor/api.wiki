## Request/Response JSONRPC 2.0
---> request
```json
{
  "jsonrpc": "2.0",
  "id": "<uuid>",
  "method": "<verb>",
  "params": { 
    "<named param 1>": { "user" : { "id":123, "email":"a@b"} },
    "<named param 2>": { "location" : { "id":456, "latitude": 45.5 } }
  }
}
```

<--- respond
```json
{
  "id": "<uuid from request>",
  "result": {
     <response to request id>
  }
}
```
<--- receive on error
```json
{
  "txid": "<uuid from request>",
  "error": {
     "code": "<code>",
     "message": "<human readable message>"
  }
}
```

## Endpoint
* wss://api.icecondor.com/v2

## Type: hello
Hello is the first message to be sent and received on the stream.

<--- receive
```json
{
  "payload" : {
    "hello": {
      "server_name" : "<server name>",
      "icecondor" : "<version string>"
    }
  }
}
```

---> send
```json
{
  "txid": "<uuid>",
  "payload": {
    "hello": {
      "device_id": "<device id>",
      "client_version: "<version id>"
    }
  }
}
```
<--- receive (optional)
```json
{
  "txid": "<uuid>",
  "response": {
    "action": "register_device"
  }
}
```

## Type: auth.token
Request a session token

---> send
```json
{
  "txid": "<uuid>",
  "payload" : {
    "auth.token": {
      "email": "<email>",
      "device_id": "<device id>",
    }
  }
}
```
<--- receive
```json
{
  "txid": "<uuid>",
  "result": {
  }
}
```
```json
{
  "txid": "<uuid>",
  "error": {
     "code": "<code>",
     "message": "Unsuccessful token request."
  }
}
```

Token
```
icecondor://android/v2/auth?access_token=<token>
```

Picked up by AndroidManifest
```
<data android:scheme="icecondor" />
```


## Type: auth.login
The api stream starts out as unauthenticated. Some commands do not need authentication.

---> send
```json
{
  "txid": "<uuid>",
  "payload" : {
    "auth.token": {
      "token": "<token>",
      "device_id": "<device id>",
    }
  }
}
```
<--- receive
```json
{
  "txid": "<uuid>",
  "result": {
  }
}
```
```json
{
  "txid": "<uuid>",
  "error": {
     "code": "<code>",
     "message": "Unsuccessful authentication."
  }
}
```

## Type: report

A location message can come from the client to record a new position. It can also come from the server to the client to report a historical position.
---> send
```json
{
  "txid": "<uuid>",
  "report": {
      "category": "location",
      "position" : {
        "latitude" : 45.5,
        "longitude" : -122.5,
      },
      "provider": "gps"
  }
}
```
<--- receive
```json
{
  "txid": "<uuid>",
  "result": {
    "ok": true
  }
}
```
```json
{
  "txid": "<uuid>",
  "error": {
     "code": "<code>",
     "message": "<human readable message>"
  }
}
```

## Type: register
```json
{ "txid": "<txid>",
  "register": {
    "device_id": "<device_id>",
    "client" : {
      "name" : "icecondor",
      "version" : "20111010",
    },
    "platform" : {
      "name" : "android",
      "version" : "2.3"
    },
    "hardware": {
      "make": "LG",
      "model": "ab-201"
  }
}
```

# Streaming Filter

The client sends a filter message to begin a stream of [[Nouns]] from the server (such as location).

## stream
    { "type": "stream",
      "noun": "location"
      "filters": [ <filter elements> ]
    }

## Filter elements
### Filter on username
      { "type":"user", "username": "donpdonp"}
### Filter on bounding box
      { "type":"boundingbox", "geometry" : 
                          {"type": "Polygon",  "coordinates": []} }

# Admin
## stats
    { "type": "status",
    }

