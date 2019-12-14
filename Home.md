# brigid

A small but useful module linked with the native platform backends.

My motivations are:
* I want to use symmetric key cryptography algorithms in love2d, because some assets should be encrypted to publish.
* I want to use HTTPS in love2d. Apple remarks the apps should use TLS.
* I want to use the native platform backends. Certification management is a tedious work, I think.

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

## Constructors

Name | Summary
----|----
[[brigid.decryptor]] | create a decryptor
[[brigid.encryptor]] | create an encryptor
[[brigid.http_session]] | create a HTTP(S) session
[[brigid.data_writer]] | create a data writer
[[brigid.file_writer]] | create a file writer

## Functions

Name | Summary
----|----
[[cryptor:update]] | update the cryptor state.
[[cryptor:close]] | close the cryptor.
[[http_session:request]] | send a HTTP(S) request
[[http_session:close]] | close the HTTP(S) session
[[view:get_string]] | get the view as a string
[[view:get_pointer]] | get the pointer of the view
[[view:get_size]] | get the size of the view in bytes
[[data_writer:write]] |
[[data_writer:get_string]] |
[[data_writer:get_pointer]] |
[[data_writer:get_size]] |
[[data_writer:close]] |
[[file_writer:write]] |
[[file_writer:close]] |
