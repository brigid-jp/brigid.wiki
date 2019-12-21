Send a HTTP(S) request.

```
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
