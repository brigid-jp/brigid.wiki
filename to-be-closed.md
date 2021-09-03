## To-be-closed variable

[[https://www.lua.org/manual/5.4/manual.html#3.3.8]]

## Examples

```Lua
do
  local writer <close> = brigid.data_writer()
  writer:write "foo\n"
  writer:write "bar\n"
  writer:write "baz\n"
end -- writer is closed
```