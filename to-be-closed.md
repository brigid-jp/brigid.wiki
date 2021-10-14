## To-be-closed variable

[[https://www.lua.org/manual/5.4/manual.html#3.3.8]]

## Examples

```Lua
do
  local data_writer <close> = brigid.data_writer()
  data_writer:write "foo\n"
  data_writer:write "bar\n"
  data_writer:write "baz\n"
end -- writer is closed
```
