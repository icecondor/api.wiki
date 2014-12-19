## auth

### auth.email

```json
<-
{ "id": "123abc",
  "method": "auth.email",
  "params": { "email": "user@example.com",
              "device_id": "ab123-ueo-342h" } 
}
->
{ "id":"123abc",
  "result":{"status":"OK"}
}
```

### auth.session
```json
<-
{ "id":"123abc",
  "method":"auth.session",
  "params":{ "device_key":"seXt2be8SH39eoHMf02NPXG64LzUnPS0iZNt+wA="}
}
->
{ "id":"123abc",
  "result":{ "user": {"id":"4f6c7fd4-9276-4887-b776-711fe465eae0"}}
}

```

## user

### user.detail
### user.update
### user.friend
### user.payment

## activity

### activity.add
### activity.stats

## stream

## stream.follow
## stream.unfollow
## stream.stats


```
