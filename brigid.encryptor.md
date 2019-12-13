Create an encryptor.

```Lua
encryptor = brigid.encryptor(cipher, key, iv, write)
```

## Parameters

Name | Type | Summary
----|----|----
cipher | [[data]] | "aes-128-cbc", "aes-192-cbc" or "aes-256-cbc"
key | [[data]] | symmetric key
iv | [[data]] | initialization vector
write | function ([[view]]) | callback for the ciphertext

## Returns

Name | Type | Summary
----|----|----
encryptor | [[cryptor]] | created encryptor
