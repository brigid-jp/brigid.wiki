Update the cryptor state, then invoke the write callback if the output data exists.

```Lua
result, message = cryptor:update(data)
result, message = cryptor:update(data, padding)
```

## Parameters

Name | Type | Summary
----|----|----
data | [[data]] | The input data
padding | boolean | Finalize or not (default: false)

## Returns

Name | Type | Summary
----|----|----
result | [[cryptor]] or [[fail]] | The cryptor on success
message | string | The error message
