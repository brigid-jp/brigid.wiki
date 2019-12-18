If there is a logical problem (e.g. bad argument), functions report the error.
Otherwise, functions return nil and an error message.

## Examples

```Lua
local result, message = pcall(brigid.file_writer, {})
assert(not result)
print(message)
```

```
bad argument #2 to '?' (string expected, got table)
```

```Lua
local result, message = brigid.file_writer "/no-such-folder/no-such-file.txt"
assert(not result)
print(message)
```

```
No such file or directory (error number 2) at stdio.cpp:23
```
