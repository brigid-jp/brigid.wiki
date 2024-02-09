Copy a data directly to the internal buffer, which can then be used to construct a string and get the pointer.

## Constructors

Name | Summary
----|----
[[brigid.data_writer]] | Create a data writer

## Functions

Name | Summary
----|----
[[data_writer:get_pointer]] | Get the pointer of the raw data
[[data_writer:get_size]] | Get the size of the raw data in bytes
[[data_writer:get_string]] | Get the raw data as a string
[[data_writer:close]] | Close the data writer
[[data_writer:write]] | Write a data
[[data_writer:reserve]] | Increase the capacity of the internal buffer

## Metafunctions

Name | Summary
----|----
__close | Alias to [[data_writer:close]]
__len | Alias to [[data_writer:get_size]]
__tostring | Alias to [[data_writer:get_string]]
