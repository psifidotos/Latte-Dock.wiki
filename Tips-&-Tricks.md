###  _Q: How to make Telegram indicators work with Latte?_  

  _**A:**_ you need the **libunity9** package installed and in Telegram desktop file at the command section: `env XDG_CURRENT_DESKTOP=unity`

_e.g._ `env XDG_CURRENT_DESKTOP=unity /home/john/bin/Telegram/Telegram -- %u`

###  _Q: How can I use a plasma taskmanager instead of the one provided by Latte?_  

  _**A:**_  You can follow the steps below:
1. Disable from `Tweaks` page the `Automatic applet shrinking when it is needed`
2. Remove the `Latte Tasks` plasmoid from `Tweaks` page
3. Enable the `Justify alignment`
4. Set `zoom to 0%` from `Appearance` page _(this is optional, Latte blocks automatically applets that use fillWidth/Height)_
5. `Drag n' drop any plasma taskmanager` you want onto Latte dock

###  _Q: How to add an "History" applet to Latte-dock ?_  

  _**A:**_
  - Create a folder
  - drag it to the latte-dock as folder view
  - click with the right mouse button on the new applet
  - click on folder view setting
  - edit the `"specify a folder field"` with `"recentdocuments://"`

###  _Q: I've moved Latte-Dock on the left screen side, but when I move the cursor it stays hidden. How can I fix it?_  

  _**A:**_ This is a known issue and the procedure is explained here [#676](https://github.com/psifidotos/Latte-Dock/issues/676)


###  _Q: How to provide uniformity for active applets (same active line) across all my docks with Latte 0.7?_  

  _**A:**_ Plasma uses the `tabbar.svg` file in order to provide how an active applet would look like. This file is located at your `theme directory/widgets/tabbar.svg`. So if the user wants to use the same line (color and thickness) found at Latte Tasks plasmoid to its applets also and the same time not messing with some lines shown at top and some at the bottom he can try the following:

1. Go to `theme directory/widgets/` and rename `tabbar.svg` to `tabbar.svg.old`
2. execute at command line `kbuildsycoca5 --noincremental` to update your cache
3. restart Latte
4. go to `Tweaks -> Active Applet Indicator -> Everywhere`

this way you will be able to have the same active line for all your applets and tasks and one which is animated also ;)

<p align="center">
<img src="https://thumbs.gfycat.com/LeftGiganticDaddylonglegs-size_restricted.gif" width="650">
</p>

###  _Q: How can I activate the **Internal Tasks Separator**?_  

  _**A:**_ 
1. activate [Edit Mode](https://github.com/psifidotos/Latte-Dock/wiki/F.A.Q.#q-how-can-i-enable-edit-mode-in-latte)
2. right click on _Tasks Plasmoid_ to show its context menu
3. activate the _**Internal Separator**_ through the context menu

<p align="center">
<img src="https://i.imgur.com/FSWWzt1.png" width="650">
</p>


###  _Q: Can I change the Previews delay in Latte taskmanager?_  

  _**A:**_ You will need to alter your layout text file

1. Close Latte
2. Open your layout text file from `~/.config/latte`
3. Try to locate your Latte plasmoid settings. Fast way to do this, search for `isInLatteDock=true` text
4. the following text sets previews delay to 150ms. Take note that this is the lowest value that can be set and work correctly.
5. Open Latte

e.g.
```
[Containments][13][Applets][68][Configuration][General]
isInLatteDock=true
previewsDelay=150
```

###  _Q: Can I disable **Unified Global Shortcuts** feature introduced with v0.8?_  

  _**A:**_ If you want Latte to trigger activation/new instance global shortcuts only for Latte plasmoid this is possible from v0.8.1 by disabling parameter `unifiedGlobalShortcuts` at file `~/.config/lattedockrc`

e.g.
```
[UniversalSettings]
...
unifiedGlobalShortcuts=false
...
```

###  _Q: Can I have different BorderlessMaximized windows option between different layouts?_  

  _**A:**_ Yes, this is possible. First enable this functionality at Latte preferences

<p align="center">
<img src="https://i.imgur.com/vh0rDF6.png" width="650">
</p>

2. Enable/Disable afterwards this functionality per layout at Latte Layout Settings.

<p align="center">
<img src="https://i.imgur.com/Q9He6tL.png" width="650">
</p>
