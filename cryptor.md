Encrypt or decrypt a data, then invoke the callback.

## Constructors

Name | Summary
----|----
[[brigid.encryptor]] | Create an encryptor
[[brigid.decryptor]] | Create a decryptor

## Functions

Name | Summary
----|----
[[cryptor:update]] | Update the cryptor state
[[cryptor:close]] | Close the cryptor


## Metafunctions

Name | Summary
----|----
__close | Alias to [[cryptor:close]]

## Examples

```Lua
local encryptor = brigid.encryptor(
    "aes-256-cbc",
    "01234567890123456789012345678901", -- 256bit key
    "0123456789012345", -- 128bit iv
    function (view)
      io.write(view:get_string())
    end)
encryptor:update("The quick brown fox jumps over the lazy dog", true)
```
