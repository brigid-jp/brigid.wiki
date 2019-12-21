Update the cryptor state.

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
result | [[Cryptor]] or [[fail]] | The cryptor on success
message | string | The error message
