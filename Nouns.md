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

## Device
 * string device_id
 * string name
 * string makemodel
 * has_one user

## Location
 * has_one device
 * has_one user

## Fence

## Group
  has_many devices
