Send a HTTP(S) request, then invoke the callbacks.

## Constructors

Name | Summary
----|----
[[brigid.http_session]] | Create a HTTP(S) session

## Functions

Name | Summary
----|----
[[http_session:request]] | Send a HTTP(S) request
[[http_session:close]] | Close the HTTP(S) session

## Metafunctions

Name | Summary
----|----
__close | Alias to [[http_session:close]]

## Examples

```Lua
local http_session = brigid.http_session {
  progress = function (now, total)
    io.write("progress ", now, "/", total, "\n")
  end;
  header = function (code, header)
    io.write("status code ", code, "\n")
    for k, v in pairs(header) do
      io.write(k, ": ", v, "\n")
    end
    io.write "\n"
  end;
  write = function (view)
    io.write(view:get_string())
  end;
}
http_session:request {
  method = "GET";
  url = "https://github.com/brigid-jp/brigid/wiki/http_session";
  header = {
    ["User-Agent"] = "Awesome-User-Agent";
  };
}
```
