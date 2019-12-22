If there is a logical problem (e.g. bad argument), the function reports the error.
Otherwise, the function returns fail and the error message.

## The notation fail

[[https://www.lua.org/work/doc/manual.html#6]]
> The notation fail means a return value representing some kind of failure or the absence of a better value to return. Currently, fail is equal to nil, but that may change in future versions. The recommendation is to always test the success of these functions with (not status), instead of (status == nil).

## Examples

### error

```Lua
local result, message = pcall(brigid.file_writer, {})
assert(not result)
print(message)
```

```
bad argument #2 to '?' (string expected, got table)
```

### fail

```Lua
local result, message = brigid.file_writer "/no-such-folder/no-such-file.txt"
assert(not result)
print(message)
```

```
No such file or directory (error number 2) at stdio.cpp:23
```
