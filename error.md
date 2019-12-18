If an logic error occurred, 




```Lua
function f()
   error() -- if logic error
   return nil, message -- if runtime error
end


result, message = function ()
end



```





A function reports error:
* an invalid argument error
* an unrecoverable error such that no memory

A function return nil and message:
* runtime error
