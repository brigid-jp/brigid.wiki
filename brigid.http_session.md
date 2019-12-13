## Function

### Synopsis

```Lua
brigid.http_session(params:table)
```

### Parameters

Name | Type | Default | Description
----|----|----|----
progress | function(now:integer, total:integer) | nil | callback for upload progress
header | function(code:integer, header:table) | nil | callback for response header
write | function(out:view) | nil | callback for response body


