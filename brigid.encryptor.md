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
write | function (out) | The callback for the ciphertext

## Returns

Name | Type | Summary
----|----|----
result | [[cryptor]] or [[fail]] | The encryptor on success
message | string | The error message

## Callbacks

### Parameters

Callback | Name | Type | Summary
----|----|----|----
write | out | [[view]] | The ciphertext data
