# brigid

A small but useful module linked with native platform backends.

My motivations are:
* I want to use symmetric key cryptography in love2d.
* I want to use HTTPS in love2d. 

This module has features:
* Small binary size because of using native platform backends.
* Love2d friendly.
* LuaJIT/FFI friendly.

## Constructors

Name | Description
----|----
[[brigid.decryptor]] | Create an decryptor.
[[brigid.encryptor]] | Create an encryptor.
[[brigid.http_session]] | Create a HTTP(S) session.

## Functions

Name | Description
----|----
[[cryptor:update]] | .
[[cryptor:close]] | .
[[http_session:reqeust]] | .
[[http_session:close]] | .
[[view:get_string]] | .
[[view:get_pointer]] | .
[[view:get_size]] | .