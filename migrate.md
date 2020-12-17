```
move cloud volume from old to new
copy lmdb-data from old to new
copy redis dump from old to new
redis stop
mv dump.rdb /var/lib/redis/
redis start
hlen session_keys to verify
copy api/settings.json
```

```
dns copy lego certs
dns reset nginx sites config for ssl
```

