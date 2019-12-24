Create a decryptor.

```Lua
result, message = brigid.decryptor(cipher, key, iv, write)
```

## Parameters

Name | Type | Summary
----|----|----
cipher | [[data]] | "aes-128-cbc", "aes-192-cbc" or "aes-256-cbc"
key | [[data]] | The symmetric key
iv | [[data]] | The initialization vector
write | function (out) | The callback for the plaintext

## Returns

Name | Type | Summary
----|----|----
result | [[cryptor]] or [[fail]] | The decryptor on success
message | string | The error message

## Callbacks

### Parameters

Callback | Name | Type | Summary
----|----|----|----
write | out | [[view]] | The plaintext data
