Parse a JSON text.

```Lua
result, message = brigid.json.parse(text)
result, message = brigid.json.parse(text, null)
```

## Parameters

Name | Type | Summary
----|----|----
text | [[data]] | The JSON text
null | value | The null value (default: nil)

## Returns

Name | Type | Summary
----|----|----
result | value or [[fail]] | The value on success
message | string | The error message
