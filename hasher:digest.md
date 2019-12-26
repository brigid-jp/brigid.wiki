Finalize the hasher state.

```Lua
result, message = hasher:finalize()
```

## Returns

Name | Type | Summary
----|----|----
result | string or [[fail]] | The digest on success
message | string | The error message
