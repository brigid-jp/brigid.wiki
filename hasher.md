Digest a message.

## Constructors

Name | Summary
----|----
[[brigid.hasher]] | Create a hasher

## Functions

Name | Summary
----|----
[[hasher:update]] | Update the hasher state
[[hasher:digest]] | Finalize the hasher state
[[hasher:close]] | Close the hasher

## Examples

```Lua
local hasher = brigid.hasher "sha256"
hasher:update "The quick brown fox jumps over the lazy dog"
io.write(hasher:digest())
```
