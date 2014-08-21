## auth

Session keys kept in redis. User accounts are kept in rethinkdb. 

Goal: keep usefullness of a compromised key database to a minimum.

incoming rpc 'auth.email' [email,device_id]
  1. creates api key, sent to user in email, not stored.
  2. store hash(api_key+device_id) => {device_id:device_id email:email}
```
hset session_keys device_key '[123ab,{device_id: "device123", email:"a"}]'
```
note: no rethink access needed, unvalidated api key creation/session key storage is low.

incoming rpc 'auth.session' [session_key]
  1. load session_key value
```
hget session_keys session_key
```
  2. if session_key not found, abort
  3. if value.user_id exists in db, authenticate as user
  4. if value.email exists in db, ensure device_id exists
  5. if value.email not in db, create user and device

## scenarios
  1. new user, new device
    * rethink users: []
    * redis session keys: []
    * RPC: api.email [some@guy device123]
    * email some@guy api_key1
    * redis create hash(api_key1+device123) {device_id: device123, email:some@guy}
    * RPC: api.session [hash(api_key1+device123)]
    * no existing email in db, create user and device, replace redis value with {device_id: device123, user_id: 1234}
    * rethink users: [{id:1234, email:some@guy, devices:[device123]}]
    * redis session keys: [{hash(api_key1+device123): {device_id: device123, user_id: 1234}}]

  2. existing user, existing device (restore access after app logout)
    * rethink users: [{id:1234, email:some@guy, devices:[device123]}]
    * redis session keys: [{hash(api_key1+device123): {device_id: device123, user_id: 1234}}]
    * RPC: api.email [some@guy, device123]
    * email some@guy api_key2
    * redis create hash(api_key2+device123) {device_id: device123, email:some@guy}
    * RPC: api.session [hash(api_key2+device123)]
    * email exists in db, ensure device_id
    * rethink users: [{id:1234, email:some@guy, devices:[device123]}]
    * redis session keys: [{hash(api_key1+device123): {device_id: device123, user_id: 1234}}, {hash(api_key2+device123): {device_id: device123, user_id: 1234}}]

  3. existing user, new device
    * RPC: api.email [new@user device456]
    * RPC: api.session [hash(api_key+device456)]

