(Engineering spike, experimental, documentation only)
## inspired by jsonrpc2, using EDN

send --> 

```edn
{ txid "<uuid>"
  payload { 
    "method" {
      "param1" "value1"
      "param2" "value2"
    }
  } 
}
```

receive <--
```edn
{ txid "<uuid>"
  result [
    { "ok" {"result1" "result1 value"} }
  ]
}
```