Create a hasher.

```Lua
result, message = brigid.hasher(hash)
```

## Parameters

Name | Type | Summary
----|----|----
hash | [[data]] | "sha1", "sha256" or "sha512"

## Returns

Name | Type | Summary
----|----|----
result | [[hasher]] or [[fail]] | The hasher on success
message | string | The error message
