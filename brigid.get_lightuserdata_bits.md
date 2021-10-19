Get the range of lightuserdata.

```Lua
result = brigid.get_lightuserdata_bits()
```

## Returns

Name | Type | Summary
----|----|----
result | integer | 32, 47 or 64

* On 32-bit systems,
  * Lua and LuaJIT support the full range (32-bits) lightuserdata.
* On 64-bit systems,
  * LuaJIT 2.0.5 or earlier supports the limited range (47-bits) lightuserdata.
  * Lua and [[LuaJIT 2.1|https://github.com/LuaJIT/LuaJIT/commit/e9af1abec542e6f9851ff2368e7f196b6382a44c]] or later support the full range (64-bits) lightuserdata.

