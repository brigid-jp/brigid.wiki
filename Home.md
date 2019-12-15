# brigid

A small but useful module linked with the native platform backends.

My motivations are:
* I want to use symmetric key cryptography algorithms in love2d, because some assets should be encrypted to publish.
* I want to use HTTPS in love2d.
* I want to use the native platform backends.

This module has features:
* Small binary size by using the native platform backends.
* Love2d and LuaJIT friendly.
* Lua 5.4 ready.

## Backends

Platform | Crypto | HTTP(S)
----|----|----
UNIX or UNIX like systems | OpenSSL EVP | libcurl easy
macOS and iOS | CommonCrypto | NSURLSession
Windows | bcrypt | WinHTTP
Android | javax.crypto | java.net.HttpURLConnection

## Interfaces

* [[Error handling]]
* [[FFI]]
* [[toclose]]

## Types

Name | Summary
----|----
[[cryptor]] | Encrypt or decrypt a data, then invoke the callback
[[http_session]] | Send a HTTP(S) request, then invoke the callbacks
[[data]] | Virtual reference of the memory block
[[view]] | Temporal reference of the memory block
[[data_writer]] | Data writer
[[file_writer]] | File writer
