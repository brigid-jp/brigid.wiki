The L&ouml;VE is built by Visual Studio 2013.
Therefore I prepare the compatible development environments.

* Microsoft Visual Studio Community 2013 with Update 5
* [[lua-5.1.5_Win64_bin.zip|https://sourceforge.net/projects/luabinaries/files/5.1.5/Tools%20Executables/lua-5.1.5_Win64_bin.zip/download]]
* [[lua-5.1.5_Win64_dll12_lib.zip|https://sourceforge.net/projects/luabinaries/files/5.1.5/Windows%20Libraries/Dynamic/lua-5.1.5_Win64_dll12_lib.zip/download]]
* [[luarocks-3.2.1-windows-32.zip|https://luarocks.github.io/luarocks/releases/luarocks-3.2.1-windows-32.zip]]

There are library dependencies:

```
LuaBinaries
  lua5.1.exe depends to lua5.1.dll
  lua5.1.lib depends to lua5.1.dll
  lua51.dll depends to lua5.1.dll
  lua51.lib depends to lua51.dll
L&ouml;VE
  love.exe depends to lua51.dll
```
