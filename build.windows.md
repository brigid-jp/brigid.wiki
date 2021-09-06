L&ouml;VE is built by Visual Studio 2013.
Therefore, I prepare the compatible development environments.

## Environments

### 64bit

* Microsoft Visual Studio Community 2013 with Update 5
* [[LuaBinaries|http://luabinaries.sourceforge.net/]]
  * [[lua-5.1.5_Win64_bin.zip|https://sourceforge.net/projects/luabinaries/files/5.1.5/Tools%20Executables/lua-5.1.5_Win64_bin.zip/download]]
  * [[lua-5.1.5_Win64_dll12_lib.zip|https://sourceforge.net/projects/luabinaries/files/5.1.5/Windows%20Libraries/Dynamic/lua-5.1.5_Win64_dll12_lib.zip/download]]
* [[LuaRocks|https://luarocks.org/]]
  * [[luarocks-3.7.0-windows-64.zip|https://luarocks.github.io/luarocks/releases/luarocks-3.7.0-windows-64.zip]]
* [[L&ouml;VE|https://love2d.org]]
  * [[love-11.3-win64.zip|https://bitbucket.org/rude/love/downloads/love-11.3-win64.zip]]

### 32bit

* Microsoft Visual Studio Community 2013 with Update 5
* [[LuaBinaries|http://luabinaries.sourceforge.net/]]
  * [[lua-5.1.5_Win32_bin.zip|https://sourceforge.net/projects/luabinaries/files/5.1.5/Tools%20Executables/lua-5.1.5_Win32_bin.zip/download]]
  * [[lua-5.1.5_Win32_dll12_lib.zip|https://sourceforge.net/projects/luabinaries/files/5.1.5/Windows%20Libraries/Dynamic/lua-5.1.5_Win32_dll12_lib.zip/download]]
* [[LuaRocks|https://luarocks.org/]]
  * [[luarocks-3.7.0-windows-32.zip|https://luarocks.github.io/luarocks/releases/luarocks-3.7.0-windows-32.zip]]
* [[L&ouml;VE|https://love2d.org]]
  * [[love-11.3-win32.zip|https://bitbucket.org/rude/love/downloads/love-11.3-win32.zip]]

## Dependencies

There are library dependencies:

Distribution | Dependencies
----|----
LuaBinaries | lua5.1.dll is required for lua5.1.exe, lua5.1.lib and lua51.dll
LuaBinaries | lua51.dll is required for lua51.lib
L&ouml;VE | lua51.dll is required for love.exe

I want to build this module link with lua51.dll to use with L&ouml;VE.
Therefore, I rename lua51.lib of LuaBinaries to lua5.1.lib.

## Layouts

### 64bit

My file layout is:

```
c:/opt/lua-x64
c:/opt/lua-x64/bin
c:/opt/lua-x64/bin/lua5.1.dll
c:/opt/lua-x64/bin/lua5.1.exe
c:/opt/lua-x64/bin/lua51.dll
c:/opt/lua-x64/bin/luarocks-admin.exe
c:/opt/lua-x64/bin/luarocks.exe
c:/opt/lua-x64/include
c:/opt/lua-x64/include/lauxlib.h
c:/opt/lua-x64/include/lua.h
c:/opt/lua-x64/include/lua.hpp
c:/opt/lua-x64/include/luaconf.h
c:/opt/lua-x64/include/lualib.h
c:/opt/lua-x64/lib
c:/opt/lua-x64/lib/lua5.1.lib
```

You can download [[64bit binaries|https://brigid.jp/pub/lua-x64.zip]], if you want.

### 32bit

My file layout is:

```
c:/opt/lua-x86
c:/opt/lua-x86/bin
c:/opt/lua-x86/bin/lua5.1.dll
c:/opt/lua-x86/bin/lua5.1.exe
c:/opt/lua-x86/bin/lua51.dll
c:/opt/lua-x86/bin/luarocks-admin.exe
c:/opt/lua-x86/bin/luarocks.exe
c:/opt/lua-x86/include
c:/opt/lua-x86/include/lauxlib.h
c:/opt/lua-x86/include/lua.h
c:/opt/lua-x86/include/lua.hpp
c:/opt/lua-x86/include/luaconf.h
c:/opt/lua-x86/include/lualib.h
c:/opt/lua-x86/lib
c:/opt/lua-x86/lib/lua5.1.lib
```

You can download [[32bit binaries|https://brigid.jp/pub/lua-x86.zip]], if you want.

## How to build

First, start the developer command prompt for Visual Studio by administrator user.
Then, build and install the module.

### 64bit

```Batchfile
%comspec% /k "C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" amd64
chcp 65001
set PATH=c:\opt\lua-x64\bin;%PATH%
luarocks --lua-version 5.1 install brigid
```

### 32bit

```Batchfile
%comspec% /k "C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" x86
chcp 65001
set PATH=c:\opt\lua-x86\bin;%PATH%
luarocks --lua-version 5.1 install brigid
```
