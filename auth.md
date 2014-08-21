## auth

Session keys kept in redis. Goal: keep usefullness of a compromised key database to a minimum.

incoming rpc 'auth.email' [email,device_id]
  1. creates api key, sent to user in email, not stored.
  2. creates hash(api_key+device_id) = device_key 
  3. stores device_key => [device_id, null]

```
hset session_keys device_key [device_id, user_id]
```

incoming rpc 'auth.session' [session_key]
  1. check session_key value
    a. if not found, abort
    b. if found and user_id is null, create user, associate user_id
    c. if found and user_id, authenticate as user

