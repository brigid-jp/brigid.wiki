Functions accept not only Lua's native string but also the raw reference to the memory block as their arguments.

A data should be either of:
* string
* number (convert to a string by Lua)
* [[view]]
* [[love.data|https://love2d.org/wiki/love.data]]
