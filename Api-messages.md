## Endpoint
wss://api.icecondor.com (v1)

wss://api.icecondor.com/v2

## Authentication
## v1
  Add a key/value pair of "oauth_token" and the token, to authorise the message as being from a particular user. 
## v2
  * authentication: client-generated pub/priv key. register pub key with email/password/device_id 
  * authorization: JSON Web Signature

## location


## v1
A location message can come from the client to record a new position. It can also come from the server to the client to report a historical position.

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

## v2
A location message can come from the client to record a new position. It can also come from the server to the client to report a historical position.

    { "type": "location",
      "date": "2010-04-30T16:50:00Z",
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "position" : {
        "latitude" : 45.5,
        "longitude" : -122.5,
      },
      "device" : { id : "123abc" }
    }

## Device register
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


# Streaming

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

