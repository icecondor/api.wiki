## auth

Session keys kept in redis. Goal: keep usefullness of a compromised key database to a minimum.

incoming rpc 'auth.email' [email,device_id]
  1. creates api key, sent to user in email, not stored.
  2. creates hash(api_key+device_id) = device_key 
  3. stores device_key => device_id

```
hset session_keys device_key device_id
```

incoming rpc 'auth.session' [session_key]
  1. load session_key value
```
hget session_keys session_key
```
  2. if not found, abort
  3. load device_id
  4. if not found, create device, create user, associate user_id-device_id
  5. if found, load user and authenticate as user

