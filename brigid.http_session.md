Create an HTTP(S) session.

```Lua
http_session = brigid.http_session(parameters)
```

## Paramters

Name | Type | Description
----|----|----
progress | function (integer, integer) |
header | function (integer, table) |
writer | function ([[view]]) |
username | string |
password | string |

## Returns

Name | Type | Description
----|----|----
http_session | [[http_session]] | created HTTP(S) session
