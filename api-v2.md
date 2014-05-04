## Request/Response
---> send
```json
{
  "type": "<type>",
  "txid": "<uuid>",
  "payload": {
     <type-specific payload>
  }
}
```

<--- receive
```json
{
  "txid": "<uuid>",
  "result": {
     <response to txid uuid>
  }
}
```
## Endpoints
* wss://icecondor.com/v2

## Hello
Hello is the first message to be sent and received on the stream.

<--- receive
```json
{
  "type": "hello",
  "txid": "<uuid>",
  "payload": {
    "server_name": "<server name>"
  }
}
```

---> send
```json
{
  "type": "hello",
  "txid": "<uuid>",
  "payload": {
    "device_id": "<device id>",
    "client_version: "<version id>"
  }
}
```

## Authentication
The api stream starts out as unauthenticated. Some commands do not need authentication.

---> send
```json
{
  "type": "authenticate",
  "txid": "<uuid>",
  "payload": {
    "email": "<email>",
    "password_hash": "<sha1-password-hash>",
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


## location

A location message can come from the client to record a new position. It can also come from the server to the client to report a historical position.
---> send
```json
{
  "type": "update",
  "txid": "<uuid>",
  "payload": {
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

## Device details
    { type: "device"
      "client" : {
        "name" : "icecondor",
        "version" : "20111010",
      },
      "platform" : {
        "name" : "android",
        "version" : "2.3"
      },
      "public_key": { "key": "abc123" }
    }


# Streaming Filter

The client sends a filter message to begin a stream of [[System Nouns]] from the server (such as location).

## stream
    { "type": "stream",
      "noun": "location"
      "stack": [ <filter elements> ]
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

