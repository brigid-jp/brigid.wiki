## brigid.decryptor(cipher, key, iv, write)

Name | Type | Description
----|----|----
`cipher` | [[data\|type.data]] | "aes-128-cbc", "aes-192-cbc" or "aes-256-cbc"
`key` | [[data\|type.data]] | symmetric key
`iv` | [[data\|type.data]] | initialization vector
`write` | function ([[view\|type.view]]) | callback to get plaintext data
