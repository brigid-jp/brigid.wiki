Create an HTTP(S) session.

```Lua
http_session = brigid.http_session(parameters)
```

## Paramters

Name | Type | Description
----|----|----
progress | function (integer, integer) | callback for progress info
header | function (integer, table) | callback for writing header data
writer | function ([[view]]) | callback for writing download data
username | string |
password | string |

## Returns

Name | Type | Description
----|----|----
http_session | [[http_session]] | created HTTP(S) session
