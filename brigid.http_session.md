Create an HTTP(S) session.

```Lua
result, message = brigid.http_session(parameters)
```

## Parameters

Name | Type | Summary
----|----|----
progress | function (integer, integer) | The callback for the progress of sending body data
header | function (integer, table) | The callback for the received header
write | function ([[view]]) | The callback for the received body data
username | [[data]] | The username to use in authentication
password | [[data]] | The password to use in authentication

## Callbacks

The callbacks explicitly cancel the task by returning false.

## Returns

Name | Type | Summary
----|----|----
result | [[http_session]] or [[fail]] | The HTTP(S) session on success
message | string | "cancel" when the callback explicitly cancel the task, or the error message
