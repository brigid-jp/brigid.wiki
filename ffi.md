## Examples

```Lua
local data
local function f(view)
  data = love.newByteData(view:get_size())
  ffi.copy(data.getFFIPointer(), view:get_pointer(), view:get_size())
end
```
