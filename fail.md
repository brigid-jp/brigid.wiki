If there is a logical problem (e.g. bad argument), the function reports the error.
Otherwise, the function returns fail and the error message.

## The notation fail

[[https://www.lua.org/manual/5.4/manual.html#6]]
> The notation fail means a false value representing some kind of failure. (Currently, fail is equal to nil, but that may change in future versions. The recommendation is to always test the success of these functions with (not status), instead of (status == nil).)

## Examples

### error

```Lua
local status, message = pcall(brigid.file_writer, {})
assert(not status)
print(message)
```

```
bad argument #2 to '?' (string expected, got table)
```

### fail

```Lua
local status, message = brigid.file_writer "/no-such-folder/no-such-file.txt"
assert(not status)
print(message)
```

```
No such file or directory (error number 2) at stdio.cpp:23
```
