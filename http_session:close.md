Close the HTTP(S) session.
In macOS, if the session remains alive when a program terminates, a fatal error may occur. To avoid this issue, please explicitly call `close`.

```Lua
result = http_session:close()
local http_session <close> = brigid.http_session(...)
```

## Returns

Name | Type | Summary
----|----|----
result | [[http_session]] | The closed HTTP(S) session
