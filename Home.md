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

## Types

Name | Summary
----|----
[[cryptor]] | Encrypt or decrypt a data, then invoke the callback
[[http_session]] | Send a HTTP(S) request, then invoke the callbacks
[[data]] | Virtual reference of the memory block
[[view]] | Temporal reference of the memory block
[[data_writer]] | Data writer
[[file_writer]] | File writer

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
[[view:get_string]] | get the raw string as a string
[[view:get_pointer]] | get the pointer of the view
[[view:get_size]] | get the size of the view in bytes
[[data_writer:write]] | write a data
[[data_writer:get_string]] | get the raw string as a string
[[data_writer:get_pointer]] | get the pointer of the data
[[data_writer:get_size]] | get the size of the data in bytes
[[data_writer:close]] | close the writer
[[file_writer:write]] | write a data
[[file_writer:close]] | close the writer
