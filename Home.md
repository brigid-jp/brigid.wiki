# brigid

## example

```Lua
local brigid = require "brigid"

local cryptor = brigid.decryptor("aes-256-cbc", key, iv, function (view)
  io.write(view:get_string())
end)
cryptor:update(ciphertext, true)

local http_session = brigid.decryptor {
  header = function (code, header)
    io.write(code, "\n")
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
  url = "https://brigid.jp/test/";
}
```

