Create a decryptor.

```Lua
result, message = brigid.decryptor(cipher, key, iv, write)
```

## Parameters

Name | Type | Summary
----|----|----
cipher | [[data]] | "aes-128-cbc", "aes-192-cbc" or "aes-256-cbc"
key | [[data]] | the symmetric key
iv | [[data]] | the initialization vector
write | function ([[view]]) | the callback for the plaintext

## Returns

Name | Type | Summary
----|----|----
result | [[cryptor]] or [[fail]] | The decryptor on success
message | string | The error message
