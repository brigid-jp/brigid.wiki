Create an HTTP(S) session.

```Lua
http_session = brigid.http_session(parameters)
```

## Paramters

Name | Type | Description
----|----|----
progress | function (integer, integer) | callback for uploading progress information
header | function (integer, table) | callback for response header
writer | function ([[view]]) | callback for downloading data
username | string |
password | string |

## Returns

Name | Type | Description
----|----|----
http_session | [[http_session]] | created HTTP(S) session
