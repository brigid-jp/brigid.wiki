# brigid

A small but useful module.

My motivations are:
* I want to use the symmetric key encryption algorithms in [[L&ouml;VE|https://love2d.org/]], because some assets should be encrypted to publish.
* I want to use HTTPS in L&ouml;VE. [[LuaSocket|http://w3.impa.br/~diego/software/luasocket/]] does not support HTTPS.
* I want to use the [[native platform backends|feature.backends]].
* I want to parse a JSON text.

This module has features:
* L&ouml;VE friendly. Most functions accept [[love.data|https://love2d.org/wiki/love.data]] as arguments.
* [[LuaJIT|https://luajit.org/]] friendly. You can use [[ffi.copy|https://luajit.org/ext_ffi_api.html#ffi_copy]] to improve performance.
* LuaJIT 2.1.0 ready.
* Lua 5.4 ready. Most types have __close metamethod.

## How to build

* [[Windows|build.windows]]
* [[iOS|build.iOS]]
* [[Android|build.android]]

Otherwise,

```Shell
luarocks install brigid
```

## How to use

* On L&ouml;VE/Android, `require "brigid"` from the main thread, because the other threads created by [[love.thread.newThread|https://love2d.org/wiki/love.thread.newThread]] do not know the proper CLASSPATH.
* On L&ouml;VE/macOS or L&ouml;VE/Windows, you can download the binary at run time. See [[bootloader example|https://github.com/brigid-jp/brigid/blob/develop/test/lua/thread.lua]] by using [[luasocket|https://w3.impa.br/%7Ediego/software/luasocket/]].

## Concepts

* [[data]]
* [[fail]]
* [[pointer]]
* [[to-be-closed]]

## Types

Name | Summary
----|----
[[cryptor]] | Encrypt or decrypt a data, then invoke the callback
[[hasher]] | Digest a message
[[http_session]] | Send a HTTP(S) request, then invoke the callbacks
[[view]] | Temporal reference of the memory block
[[data_writer]] | Data writer
[[file_writer]] | File writer

## Functions

Name | Summary
----|----
[[brigid.get_lightuserdata_bits]] | Get the range of lightuserdata
[[brigid.get_version]] | Get the version of the module
[[brigid.json.array]] | Create an empty JSON array
[[brigid.json.parse]] | Parse a JSON text

## Values

Name | Summary
----|----
brigid.null | Lightuserdata represents a null pointer
