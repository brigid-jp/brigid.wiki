If there is a logical problem (e.g. bad argument), functions report the error.
Otherwise, functions return nil and an error message.

## Example

```Lua
brigid.file_writer {}
```

```Lua
local result, message = brigid.file_writer "/no-such-folder/no-such-file.txt"
assert(not result)
print(message)
```
