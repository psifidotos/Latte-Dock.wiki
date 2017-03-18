###  _Q: What is Latte Dock and how it begun?_

  _**A:**_ **Latte Dock** is a dock based on plasma frameworks and a direct successor of [Now Dock](https://github.com/psifidotos/nowdock-panel). **Latte** is the combined effort from the developers of [Now Dock](https://github.com/psifidotos/nowdock-panel) and [Candil Dock](https://github.com/audoban/Candil-Dock)

###  _Q: How Latte Dock (auto)starts and why a widget is provided?_

  _**A:**_ **Latte** starts from the menu; there is no need to place the widget on your desktop. It is there for testing purposes. The automatic start can be enabled by double-clicking on autostart icon from `settings:/workspace/session/` and than by clicking on `"Add program"` button.
Furthermore, to allow its use, in the only KDE environment, enable the dedicated check box, on `"Advanced"` dialog

###  _Q: Ok I did enable autostart for Latte Dock, but it doesn't work._

  _**A:**_ A quick and dirty workaround is to delete **Latte** from the autostart list of programs and create a shell script to do the job:  
`#!/bin/sh`  
`sleep 5 && latte-dock`  
Save it under some directory for your scripts, make it executable and from  System settings-> Workspace -> Startup and shutdown -> Autostart -> Add script -> choose your script. 

###  _Q: Did any other dock inspire you? How Latte Dock compares to other docks?_

  _**A:**_ **Latte** have an architecture inspired and based on Plasmashell, but there has also been some inspiration taken from Plank eg: the Visibility modes.

###  _Q: What technology/programming language does it make use of?_

  _**A:**_ **Latte** is mostly written on **Qt/QML** and **C++14**, but this project would not be possible without [**KDE Frameworks5**](https://api.kde.org/frameworks/index.html).

###  _Q: Ok, you convinced me to try it! How can I install it and which are it's dependencies?_

  _**A:**_, Download the sources and build **Latte** also remember install the dependencies. Please read [README](https://github.com/psifidotos/Latte-Dock/blob/master/README.md) and [INSTALLATION](https://github.com/psifidotos/Latte-Dock/blob/master/INSTALLATION.md). But if you have problems or doubts you can [ask us](https://github.com/psifidotos/Latte-Dock/issues/203). 

###  _Q: Which distributions have packages for it, so to install it via P.M. ?_

  _**A:**_ __openSUSE:__ is our distribution mainly, we recommend this [Repository](https://software.opensuse.org/download.html?project=home%3Aaudoban&package=latte-dock)

  __Arch:__ you can install [Latte Dock](https://aur.archlinux.org/packages/latte-dock-git/) with an AUR helper.

  __Gentoo:__ you have to create the kde-misc/latte-dock/ directory under your [custom overlay](https://wiki.gentoo.org/wiki/Custom_repository), `cd` in it and save this [ebuild](https://paste.pound-python.org/show/yj03fyrzSfZlDNNiwKTY/) as latte-dock-9999.ebuild in there. Run `ebuild latte-dock-9999.ebuild manifest` and emerge as usual. If you need to work with a specific branch or commit, don't install manually but rather set in the ebuild the variables EGIT_BRANCH="..." or/and EGIT_COMMIT=".." respectively. Read [here](https://devmanual.gentoo.org/eclass-reference/git-r3.eclass/index.html) for details.

###  _Q: What are some basic configuration options?_

  _**A:**_ **Latte** is highly configurable. We invite you to explore and configure latte to your pleasure from the config window. 👍 
But some special features are: Visibility, Zoom Effect and Add widgets/plasmoids from Plasma5.

###  _Q: Where is the configuration(s) stored?_

  _**A:**_ Be careful!!
`cat ~/.config/lattedock-appletsrc`
`cat ~/.config/lattedockrc`

###  _Q: Inside `~/.config/lattedock-appletsrc` I see various stuff. Can you explain a little the idea behind those?_

 _**A:**_ Config is organized based on `Containments` (eg `[Containments][1]`). Each of those have a number to distiguish one from the other and each one also has different blocks of options. That's where `applets` come in to play and each `Containment` has it's applets (usually one - `[Containments][1][Applets][2]`).  So it goes like:  

 `[Containments][NumberOfContainemt][Applets][NumberOf_Applet]`  

Now, applet-2 maybe a series of launchers, a Plasma Widget, anything. Each and every applet also has multiple blocks of configuration. A block might be for generic _applet_ configuration (eg `[Containments][1][Applets][2]`) or about some more specific options (eg `[Containments][1][Applets][2][Configuration][General]`).

 As you can tell we can't write all about those numerous options, but here is the deal: You can tweak every applet seperately, you can change the appereance order of applets with `appletOrder=No_of_Applet;No_of_Another`, under `[Containments][1][General]`* , you can manually change the `iconSize` in the same block, if want `shadows`, what the `zoomLevel` has to be and etc. A **sample** is provided [here](http://pastebin.ca/3772307) to see for your self. 

 *You see, it _contains_ all the other applets and you tweak under _general_ options

###  _Q: What are some expert configuration options to never mess with?_
 _**A:**_ None is forbiden, as long as you take _frequent backups_ of your configuration. Use [cron](https://www.cyberciti.biz/faq/how-do-i-add-jobs-to-cron-under-linux-or-unix-oses/) or similar software to automate the procedure and place them in an safe place.

###  _Q: Ok now Latte can't launch. Is there any sample config to restore to?_

 _**A:**_ You have been told to take backups. Unfortunatelly unless you post your configuration to get help, little can be done now; just `killall -9 latte-dock`, delete your configuration and restart Latte in order to reconfigure it. A configuration exists [here](http://pastebin.ca/3772307) but it's most likely useless to you.

###  _Q: Can I tweak things like Dock's distance from the screen's border?_  

 _**A:**_ You can minimize the distance, but not directly tweak it. Go to Latte Setting -> Tweaks and select "Shrink thickness margins"

###  _Q: Can I tweak a launcher's ico or it's command parameteres?_  

 _**A:**_ Unfortunatelly no, as of version 0.5.91 this and/or custom launchers are not possible.

###  _Q: Can I rearrange misplaced launchers and applets through the configuration files?_

 _**A:**_ If you misplaced a **launcher** (or a whole applet), open `~/.config/lattedock-appletsrc`. Search your launcher and decide where you want to place it. Cut `;file:///usr/share/applications/myapp.desktop` (yes, the semicolon too) and paste it after the launcher - and before it's semicolon - you wish. **Be very careful**; Only the last launcher doesn't need a semicolor afterwards! So if you are copying your launcher between two others, you have to make sure that both _before and after_ your launcher, a semicolon exists. Let's see an example; let's say you need to copy `transmission-qt` launcher:

`..;file:///usr/share/applications/kchmviewer.desktop;file:transmission-qt;file:....`

If what you want to reposition is a whole **applet**, rather than a launcher in an applet, you will find `appletOrder` very usefull. Just note your applet's number and change the order in which applets are written in the previously mentioned option. Have I mentioned to keep a backup before you edit? I did now.

###  _Q: What effects does Latte Dock provide? Can launchers rotate, shake or dim when clicked?_
  
 _**A:**_ Latte only has the zoom effect and the shadows, but we are very concerned about delivering an excellent user experience.

###  _Q: How can someone shutdown *any* effect, so the icons do absolutely nothing when clicked?_

 _**A:**_ You can disable all animations through **Latte Configuration Window -> Appearance -> Animations -> None**

###  _Q: I set Animations to "None", but when clicking on an launcher it's icon is momentarily disappeared._

 _**A:**_ This bug is _already_ fixed in current master and will be included in the next (0.6.0) release. So all you have to do is `git pull` the latest changes of master, or wait for the next stable version if you like so.

###  _Q: So far so good, but Wayland is the future. What the plans are on this?_

_**A:**_ We plan it for Plasma 5.10, but we are working from now on to offer experimental support

###  _Q: When support for Wayland is provided, will Latte Dock remove it's auto magical dependency of X11?_

_**A:**_ It's still a long way off for Wayland to replace X11, but it's possible to build **Latte** without dependencies X11, however we are still working on supporting Wayland.

###  _Q: As of writing this F.A.Q. , what is the problem with Qt5.8?_

 _**A:**_ If you are brave enough to mess with technical details, you may want to look [here](https://github.com/psifidotos/Latte-Dock/issues/183) and [here](https://bugreports.qt.io/browse/QTBUG-59044)

###  _Q: Is there any other hickup or potential problem I should be careful of?_  

 _**A:**_ Software as everything else in life, isn't perfect; we constantly try to make a better software and you can help
us out with this by reporting every possilbe problem you may find. To answer the question though, there isn't a bug serious enough to prevent you from trying **Latte Dock**.

###  _Q: Are there any hopes and wishes for features from the Plasma upstream?_

###  _Q: How often new versions will be released and what are your plans?_

###  _Q: I am a complete newbie but I want to help you somehow. What can I do?_

 _**A:**_ As we write this F.A.Q. much help is needed to make **Latte** stable with multiscreen setups. You could clone the
`multiscreens` branch and report back any issues. Also normal bug reports, reports about problems with specific Plasma or Qt versions, strange desktop behavior or even wishes about new features are all welcome :-)


###  _Q: I know how to program. What can I do?_  

  _**A:**_ First step is to know what you are after and then to `fork` this repo; after that you can hunt bugs, add new features - or make more stable those already existing. Discuss your changes and if they are good and reasonable enough, we are more than happy for your pull request.

###  _Q: How can I get a crash backtrace ?_
  
  _**A:**_ 
  - Install **ddd**
  - Close Latte's instances by running the command:`killall -9 latte-dock`
  - Run on the terminal, the command: `ddd --gdb --debugger latte-dock` or for the advanced debug mode: `ddd --gdb --debugger latte-dock --debug --with-window --graphics --mask`
  - When it crashes, click `status` from the ddd's menu and then select `backtrace`
  - By reporting the backtrace to the developers, it might be useful in order to solve the issue

###  _Q: How can I install from the current master branch ?_  

  __**A:**__ You can easily, download and instal from the last master branch by running a script with commands:
  - `git clone https://github.com/psifidotos/Latte-Dock.git`
  - `cd Latte-Dock`
  - `sh install.sh`
 The last command might ask for your root password, just before installing.

###  _Q: How can I install from a specific branch ?_  

  __**A:**__  If you wish test some features currently non existing in `master` branch, you have to `checkout` the branch you wish to install. Let's say you need the `multi2` branch:  
  - `git clone https://github.com/psifidotos/Latte-Dock.git`
  - `cd Latte-Dock` 
  - `git pull` 
  - `git branch multi2`
  - `git checkout multi2`
  - `git pull origin multi2`  
 Compile as usual.

###  _Q: How to add an "History" applet to Latte-dock ?_  

  _**A:**_
  - Create a folder
  - drag it to the latte-dock as folder view
  - click with the right mouse button on the new applet
  - click on folder view setting
  - edit the `"specify a folder field"` with `"recentdocuments://"`

###  _Q: I added the applet, but it is shown without a shadow like the rest of the icons_  

  _**A:**_ Well, if an applet (or more) hasn't a shadow, you should either double-check that option `All` is set under Latte Settings -> Appereance, or append `shadows=All` under the proper* containment's `General` settings. 

  *That is usually this -> [1]

###  _Q: Is Latte a semantic dock ? what does it mean ?_
  _**A:**_ With "semantic desktop" refers to the ability to identify significant relationships between files and people with the goal of providing useful information to the user himself
Latte can therefore be considered a dock semantics, as it allows you to manage launchers on the basis of pre-defined user's activities

###  _Q: What happens if I drag files on launchers ? ...and about the folder-view, what happens ?_
  _**A:**_ Happens that the file is passed as a parameter to the affected application, creating a new instance (eg passing a imagine to kolourpaint's launcher will open the application with the passed image)
  _**A:**_ About the folder-view, from KDE Plasma 5.10 will be allowed to KDE Plasma users, of navigate folders by just hovering the mouse cursor over them by drag and drop

###  _Q: Are there known compatibility issues, with some specific graphics driver ?_

  _**A:**_ If you have Intel Graphics and experiment problems with the rendering e.g. pixelated graphics, corrupt text, etc, you can try changing the rendering method 2D from `SNA` to `UXA`.

_/etc/X11/xorg.conf.d/20-intel.conf_
```
section "Device"
   Identifier  "Intel Graphics"
   Driver      "intel"
   Option      "AccelMethod"  "uxa"
EndSection
```
