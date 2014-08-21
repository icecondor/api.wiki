## auth

Session keys kept in redis. Goal: keep usefullness of a compromised key database to a minimum.

incoming rpc 'auth.email' [email,device_id]
  1. creates api key, sent to user in email, not stored.
  2. creates hash(api_key+device_id)creates a session key and stores it in redis.

```
hset session_keys device_key [device_id, user_id]
```

