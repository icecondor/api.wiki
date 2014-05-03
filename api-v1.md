## Endpoints
* tcp://api.icecondor.com:2020
* ws://api.icecondor.com 

# Commands

## Authentication
  Add a key/value pair of "oauth_token" and the token, to authorise the message as being from a particular user. 

send
```json
{"type":"auth", "oauth_token":"iUfD1VNure4rucCOkmA"}
```
expect
```json
{"type":"auth","status":"OK","user":{ ... } }
```

## Location Report

A location message comes from the client to record a new position and from the server to report a historical position.

```json
    { "type": "location",
      "date": "2010-04-30T16:50:00Z",
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "position" : {
        "latitude" : 45.5,
        "longitude" : -122.5,
      },
      "client" : {
        "name" : "icecondor",
        "version" : "20111010",
        "platform" : {
          "name" : "android",
          "version" : "2.3"
        }
      }
    }
```

## Follow a user
send
```json
{"type":"follow","username":"iss"}
```
expect
```json
{
    "type": "follow",
    "username": "iss",
    "status": "OK",
    "message": "following public profile"
}
```

# Admin messages
## stats
```json
{ "type": "status",
}
```
