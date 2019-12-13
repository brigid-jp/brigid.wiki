Create an decryptor.

```Lua
decryptor = brigid.decryptor(cipher, key, iv, write)
```

## Parameters

Name | Type | Description
----|----|----
cipher | [[data]] | "aes-128-cbc", "aes-192-cbc" or "aes-256-cbc"
key | [[data]] | symmetric key
iv | [[data]] | initialization vector
write | function ([[view]]) | callback for writing plaintext data

## Returns

Name | Type | Description
----|----|----
decryptor | [[cryptor]] | created decryptor
