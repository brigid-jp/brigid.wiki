Send a HTTP(S) request.
If the request body exists, the progress callback is invoked once or more.
Then, the header callback is invoked.
If the response body exists, the write callback is invoked once or more.

```Lua
result, message = http_session:request(parameters)
```

## Parameters

Name | Type | Summary
----|----|----
method | [[data]] | The request method (default: "GET")
url | [[data]] | The request url
header | table | The request header fields
data | [[data]] | The request body data
file | [[data]] | The request body file

## Returns

Name | Type | Summary
----|----|----
result | [[http_session]] or [[fail]] | The HTTP(S) session on success
message | string | The error message
