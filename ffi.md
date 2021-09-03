## Examples

```Lua
local data
local function f(view)
  data = love.newByteData(view:get_size())
  ffi.copy(data.getFFIPointer(), view:get_pointer(), view:get_size())
end
```

## Tweets in Japanese

* https://twitter.com/brigid_jp_/status/1204574494578229248
* https://twitter.com/brigid_jp_/status/1204576102837960705
* https://twitter.com/brigid_jp_/status/1204578006313795584
* https://twitter.com/brigid_jp_/status/1204583004976242689
* https://twitter.com/brigid_jp_/status/1204584726872219649
