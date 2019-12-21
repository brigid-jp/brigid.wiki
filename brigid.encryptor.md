Create an encryptor.

```Lua
result, message = brigid.encryptor(cipher, key, iv, write)
```

## Parameters

Name | Type | Summary
----|----|----
cipher | [[data]] | "aes-128-cbc", "aes-192-cbc" or "aes-256-cbc"
key | [[data]] | The symmetric key
iv | [[data]] | The initialization vector
write | function ([[view]]) | The callback for the ciphertext

## Returns

Name | Type | Summary
----|----|----
result | [[cryptor]] or [[fail\|error]] | The encryptor on success, or fail.
message | string | the error message
