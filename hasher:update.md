Update the hasher state.

```Lua
result, message = hasher:update(data)
```

## Parameters

Name | Type | Summary
----|----|----
data | [[data]] | The input data

## Returns

Name | Type | Summary
----|----|----
result | [[hasher]] or [[fail]] | The hasher on success
message | string | The error message
