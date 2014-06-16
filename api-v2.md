## Request/Response JSONRPC 2.0
---> request
```json
{
  "jsonrpc": "2.0",
  "id": "<uuid>",
  "method": "<action verb>"
  "params": { 
    "<verb param 1>": { /* noun. user, location, etc */ },
    "<verb param 2>": { /* noun. user, location, etc */ }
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

## Endpoints
* wss://icecondor.com/api/v2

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

## Type: authenticate
The api stream starts out as unauthenticated. Some commands do not need authentication.

---> send
```json
{
  "txid": "<uuid>",
  "payload" : {
    "authenticate": {
      "email": "<email>",
      "password_hash": "<sha1-password-hash>",
    }
  }
}
```
<--- receive
```json
{
  "txid": "<uuid>",
  "result": {
     "session_key": "<session key>"
  }
}
```
```json
{
  "txid": "<uuid>",
  "error": {
     "code": "<code>",
     "message": "Unsuccessful login."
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

