Write a data.

```Lua
result, message = file_writer:write(data)
```

## Parameters

Name | Type | Summary
----|----|----
data | [[data]] | The data to write

## Returns

Name | Type | Summary
----|----|----
result | [[file_writer]] or [[fail]] | The file writer on success
message | string | The error message
