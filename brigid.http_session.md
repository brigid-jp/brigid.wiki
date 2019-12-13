Create an HTTP(S) session.

```Lua
http_session = brigid.http_session(parameters)
```

## Paramters

Name | Type | Description
----|----|----
progress | function (integer, integer) | callback for the progress of sending body data
header | function (integer, table) | callback for the received header
writer | function ([[view]]) | callback for the received body data
username | string |
password | string |

## Returns

Name | Type | Description
----|----|----
http_session | [[http_session]] | created HTTP(S) session
