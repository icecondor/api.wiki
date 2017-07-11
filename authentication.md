# Registration

Locations are created per-device. A device has a token that allows a client to write new entries. Creating a token is a matter of giving a device id, receiving an email token, and hashing the two to create a device key.

```
{ "id": "0", "method": "auth.email", "params" : { "email": "icecondor@docs.example", "device_id": "device-2017
jul10-sample" }}
```


# Authentication

