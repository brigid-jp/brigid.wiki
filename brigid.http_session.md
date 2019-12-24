Create an HTTP(S) session.

```Lua
result, message = brigid.http_session(parameters)
```

## Parameters

Name | Type | Summary
----|----|----
progress | function (now, total) | The callback for the progress of sending body data
header | function (code, header) | The callback for the received header
write | function (body) | The callback for the received body data
username | [[data]] | The username to use in authentication
password | [[data]] | The password to use in authentication

## Returns

Name | Type | Summary
----|----|----
result | [[http_session]] or [[fail]] | The HTTP(S) session on success
message | string | "cancel" when the callback explicitly cancel the task, or the error message

## Callbacks

The callbacks explicitly cancel the task by returning false.

### Parameters

Callback | Name | Type | Summary
----|----|----|----
progress | now | integer |
progress | total | integer |
header | code | header |
header | header | table |
write | body | [[view]] |
