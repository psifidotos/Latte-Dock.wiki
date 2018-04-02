_First try to clean your qt cache, [#788](https://github.com/psifidotos/Latte-Dock/issues/788), [kubuntu bug 1736765](https://bugs.launchpad.net/kubuntu-ppa/+bug/1736765):_

1. **Close Latte**
2. **In folder** `~/.cache/lattedock/qmlcache/` **remove everything**
3. **Start Latte again**

_Use the following guidelines:_

- **Install ddd**
- **ddd latte-dock**
- **in ddd window write and execute, run**
- **when it crashes, click status from the menu, backtrace**
- **This will show you a window with numbered lines, this could be helpful for us...**

_If the crash is from QML you should try the following:_

- **run command:** `env QV4_FORCE_INTERPRETER=1 latte-dock -d`
- **if the above doesnt provide enough info again you could try:** `env QV4_FORCE_INTERPRETER=1 ddd --debugger /bin/gdb latte-dock` **that should provide more infos if the debug packages are installed**

_if nothing from the above in order to check if the crash is from a specific plasmoid:_

1. **Use Latte only with default Layout (does it crash?)**
2. **If it doesnt crash start adding one by one your plasmoids to check their behavior if the crash Latte...**
--------

_so if someone knows that in the day latte will crash, can use the above to give us the backtrace... 95% for that backtrace we can know if the crash is in our side..._