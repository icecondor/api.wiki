# Reporting
## location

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

# Filtering

Send a filter message to begin a stream of noun messages (such as location)

## filter
    { "type": "filter",
      "stack": [ <filter elements>
               ]
      ]
    }

## filter elements
### Filter on username
    {"type":"user", "username": "donpdonp"}
### filter on bounding box
    {"type":"boundingbox", "geometry" : 
                          {"type": "Polygon",  "coordinates": []} }

# Admin
## stats
    { "type": "status",
    }