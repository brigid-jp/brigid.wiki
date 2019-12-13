## Synopsis

```Lua
brigid.http_session(
    parameters) -- [table]
```

## Parameters

### progress

```Lua
parameters.progress = function (
    now, -- [integer]
    total) -- [integer]
end
```

### header

```Lua
parameters.header = function (
    code, -- [integer]
    header) -- [table]
```

### write

```Lua
parameters.write = function (
    data) -- [view]
```

### username

```Lua
parameters.username = [string]
```

### password

```Lua
parameters.password = [string]
```
