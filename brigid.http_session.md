Create an HTTP(S) session.

```Lua
http_session = brigid.http_session(parameters)
```

## Parameters

Name | Type | Summary
----|----|----
progress | function (integer, integer) | callback for the progress of sending body data
header | function (integer, table) | callback for the received header
writer | function ([[view]]) | callback for the received body data
username | [[data]] | username to use in authentication
password | [[data]] | password to use in authentication

## Returns

Name | Type | Summary
----|----|----
http_session | [[http_session]] | created HTTP(S) session
