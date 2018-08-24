_First try to clean your qt cache, [#788](https://github.com/psifidotos/Latte-Dock/issues/788), [kubuntu bug 1736765](https://bugs.launchpad.net/kubuntu-ppa/+bug/1736765):_

1. **Close Latte**
2. **In folder** `~/.cache/lattedock/qmlcache/` **remove everything**
3. **Start Latte again**

_Use the following guidelines:_

- **Install `ddd`**
- **`ddd latte-dock`**
- **in ddd window write and execute, `run`**
- **when it crashes, click `Status` from the menu, `Backtrace`**
- **This will show you a window with numbered lines that could be helpful for us...**

_If the crash is from QML you should try the following:_

- **run command:** `env QV4_FORCE_INTERPRETER=1 latte-dock -d`
- **if the above does not provide enough info you could try: `env QV4_FORCE_INTERPRETER=1 ddd --debugger /bin/gdb latte-dock` that should provide more information if the debug packages are installed**

_if nothing from the above succeeds you could try to check if the crash is related to specific plasmoid:_

1. **Use Latte only with default Layout (does it crash?)**
2. **If it doesnt crash start adding one by one your plasmoids to check their behavior and if they crash Latte...**
--------

_If anyone knows that during the day Latte will crash, he can use the previous suggestions to give us a meaningful backtrace... For 95% of the cases that backtrace can help us identify if the crash is in our side..._