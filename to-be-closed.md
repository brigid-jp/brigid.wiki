## Lua 5.4 Examples

```Lua
do
  local <close> writer = brigid.data_writer()
  writer:write "foo\n"
  writer:write "bar\n"
  writer:write "baz\n"
end -- writer is closed
```