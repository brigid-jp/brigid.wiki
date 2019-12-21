Create a file writer.

```Lua
result, message = brigid.file_writer(path)
```

## Parameters

Name | Type | Summary
----|----|----
path | [[data]] | The path of the file

## Returns

Name | Type | Summary
----|----|----
result | [[file_writer]] or [[fail]] | The file writer on success
message | string | The error message
