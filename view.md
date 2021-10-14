Temporal reference of the memory block. The module constructs a view of the internal buffer and provides it to the callback.

## Functions

Name | Summary
----|----
[[view:get_pointer]] | Get the pointer of the view
[[view:get_size]] | Get the size of the view in bytes
[[view:get_string]] | Get the raw data as a string

## Metafunctions

Name | Summary
----|----
__len | Alias to [[view:get_size]]
__tostring | Alias to [[view:get_string]]
