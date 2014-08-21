## auth

incoming rpc auth.email creates a session key and stores it in redis.
hset session_keys device_key device_id
