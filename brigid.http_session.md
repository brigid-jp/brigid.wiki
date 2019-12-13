## Synopsis

```Lua
brigid.http_session {
  progress = function (now, total) end;
  header = function (code, header) end;
  write = function (data) end;
  username = "";
  password = "";
}
```
