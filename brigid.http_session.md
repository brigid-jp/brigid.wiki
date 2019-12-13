## Synopsis

```Lua
http_session = brigid.http_session {
  progress = function (now, total) end;
  header = function (code, header) end;
  write = function (data) end;
  username = "";
  password = "";
}
```
