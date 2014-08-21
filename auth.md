## auth

Session keys kept in redis. User accounts are kept in rethinkdb. 

Goal: keep usefullness of a compromised key database to a minimum.

incoming rpc 'auth.email' [email,device_id]
  1. creates api key, sent to user in email, not stored.
  2. store hash(api_key+device_id) => [device_id,{email:email}]
```
hset session_keys device_key '[123ab,{email:"a"}]'
```
note: no rethink access needed, unvalidated api key creation/session key storage is low.

incoming rpc 'auth.session' [session_key]
  1. load session_key value
```
hget session_keys session_key
```
  2. if not found, abort
  3. load device_id, extra
  4. if extra == hash, ensure user exists
  5. ensure device exists

## scenarios
  1. new user, new device
    * before
    * rethink users: []
    * redis session keys: []

  1a. api.email [new@user device123]
  1b. api.session [hash(api_key+device123)]
    * after
    * rethink users: [{id:123, email:some@guy}]
    * redis session keys: [{hash(api_key+device123): device123]

2. existing user, existing device (restore access)
2a. api.email [new@user device123]
2b. api.session [hash(api_key+device123)]

3. existing user, new device
2a. api.email [new@user device456]
2b. api.session [hash(api_key+device456)]

