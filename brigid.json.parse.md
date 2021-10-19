Parse a JSON text.

```Lua
result, message = brigid.json.parse(data)
result, message = brigid.json.parse(data, null)
```

## Parameters

Name | Type | Summary
----|----|----
data | [[data]] | A JSON text
null | value | null value (default: nil)

## Returns

Name | Type | Summary
----|----|----
result | value or [[fail]] | The value on success
message | string | The error message
