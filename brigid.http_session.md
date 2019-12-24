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

### Parameters

Callback | Name | Type | Summary
----|----|----|----
progress | now | integer | The number of bytes uploaded
progress | total | integer | The total number of bytes expects to upload
header | code | header | The response status code
header | header | table | The response header fields
write | body | [[view]] | The response body data

### Returns

The callbacks can explicitly cancel the task by returning false.
Otherwise, the result is ignored.
