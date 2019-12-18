## Examples

```Lua
do
  local <toclose> writer = brigid.data_writer()
  writer:write "foo\n"
  writer:write "bar\n"
  writer:write "baz\n"
end -- writer is closed
```