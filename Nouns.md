## User
 * string username
 * string email
 * string name
 * has_many devices

v1
```
{
    "_id": "2af33a50926ec2e509887b33e6071073",
    "_rev": "6-84e8218b032cf32818d77f45fc5b1205",
    "username": "donpdonp",
    "email": "don.park@gmail.com",
    "password": "$2a$10$DIJn8kaRBpiGogLRyE1IJ.5/UTgo14Og6MjtfSObmYGb3XtCmzhBK",
    "oauth_token": "abc12345",
    "friends": [
        "frontpage",
        "zenlinux"
    ],
    "updated_at": "2014-01-17T18:31:25Z",
    "created_at": "2012-10-18T03:44:26Z",
    "type": "user"
}
```

v2 table 'users'
```json
{
    "id": "824e612c-cb88-4b5c-9567-7e6c3a9eb012",
    "email": don.park@gmail.com,
    "devices": [
        "device-4a420471-1eec-41fa-adf9-06953120cc8a"
    ]
}
```

## Device
 * string device_id
 * string name
 * string makemodel
 * has_one user

## Location
 * has_one device
 * has_one user

v1
```
{
    "_id": "ffff953d-e71b-479e-8aee-3b7d3b35ff22",
    "_rev": "1-060d409d2f0fc9bd8b2e5aa0856d94ba",
    "position": {
        "accuracy": 19,
        "altitude": 10,
        "longitude": -122.64414168,
        "latitude": 45.51321667
    },
    "username": "donpdonp",
    "ac_power": true,
    "battery_level": 81,
    "velocity": 0,
    "provider": "gps",
    "date": "2014-04-26T04:25:13Z",
    "type": "location",
    "heading": 0
}
```

v2
```json
{

    "accuracy": 39 ,
    "class": "com.icecondor.eaglet.db.activity.GpsLocation" ,
    "date": "2014-10-17T16:39:23.971Z" ,
    "device_id": "device-121f83ff-11d0-4e88-a8c8-63c803889b7c" ,
    "id": "39660d0f-e051-4ecf-87cc-308fc8150e09" ,
    "latitude": 45.53604764 ,
    "longitude": -122.68711229 ,
    "provider": "gps" ,
    "type": "location" ,
    "user_id": "7984bfd3-b37d-4017-a6b7-e6855d625075"
}
```


## Fence

## Group
  has_many devices
