# brigid

A small but useful module linked with native platform backends.

My motivations are:
* I want to use symmetric key cryptography in love2d.
* I want to use HTTPS in love2d. 

This module has features:
* Small binary size because of using native platform backends.
* Love2d and LuaJIT friendly.
* Lua 5.4 ready.

## Constructors

Name | Summary
----|----
[[brigid.decryptor]] | create a decryptor
[[brigid.encryptor]] | create an encryptor
[[brigid.http_session]] | create a HTTP(S) session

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
