Create an encryptor.

```Lua
encryptor = brigid.encryptor(cipher, key, iv, write)
```

## Parameters

Name | Type | Description
----|----|----
cipher | [[data]] | "aes-128-cbc", "aes-192-cbc" or "aes-256-cbc"
key | [[data]] | symmetric key
iv | [[data]] | initialization vector
write | function ([[view]]) | callback for writing ciphertext data

## Returns

Name | Type | Description
----|----|----
encryptor | [[cryptor]] | created encryptor
