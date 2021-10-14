Get the pointer of the raw data.

```Lua
result = data_writer:get_pointer()
```

## Returns

The returned pointer might be invalidated by subsequent calls to [[data_writer:write]].

Name | Type | Summary
----|----|----
result | [[pointer]] | The pointer of the raw data
