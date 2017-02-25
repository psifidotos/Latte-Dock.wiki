Frequently Asked Questions

* **Q:** What is Latte Dock and how it begun?

* **Q:** How Latte Dock (auto)starts and why a widget is provided?

  **A:** **Latte** starts from the menu; there is no need to place the widget on your desktop. It is there for testing purposes. The automatic start can be enabled by double-clicking on autostart icon from `settings:/workspace/session/` and than by clicking on `"Add program"` button.
Furthermore, to allow its use, in the only KDE environment, enable the dedicated check box, on `"Advanced"` dialog

* **Q:** Ok I did enable autostart for Latte Dock, but it doesn't work.

  **A:** A quick and dirty workaround is to delete **Latte** from the autostart list of programs and create a shell script to do the job:  
`#!/bin/sh`  
`sleep 5 && latte-dock`  
Save it under some directory for your scripts, make it executable and from  System settings-> Workspace -> Startup and shutdown -> Autostart -> Add script -> choose your script. 

* **Q:** Did any other dock inspire you? How Latte Dock compares to other docks?

* **Q:** What technology/programming language does it make use of?

  **A:** **Latte** is mostly writes on **Qt/QML** and **C++14**, but this project would not be possible without **KDE Frameworks5**.

* **Q:** Ok, you convinced me to try it! How can I install it and which are it's dependencies?

* **Q:** Which distributions have packages for it, so to install it via P.M. ?

  **A:** If you are running Arch, you can install [Latte Dock](https://aur.archlinux.org/packages/latte-dock-git/) with an AUR helper.
If you are running Gentoo, you have to create the kde-misc/latte-dock/ directory under your [custom overlay](https://wiki.gentoo.org/wiki/Custom_repository), `cd` in it and save this [ebuild](https://paste.pound-python.org/show/yj03fyrzSfZlDNNiwKTY/) as latte-dock-9999.ebuild in there.

* **Q:** Where is the configuration(s) stored?

  **A:** Be careful!!
`cat ~/.config/lattedock-appletsrc`
`cat ~/.config/lattedockrc`

* **Q:** What are some basic configuration options?

  **A:** **Latte** is highly configurable. We invite you to explore and configure latte to your pleasure. 👍 
But some special features are: Visibility, Zoom Effect and Add widgets/plasmoids from Plasma5.

* **Q:** What are some expert configuration options to never mess with?

* **Q:** Ok now Latte can't launch. Is there any sample config to restore to?

* **Q:** Can I tweak things like Dock's distance from the screen's border?

* **Q:** Can I tweak a launcher's ico or it's command parameteres?

* **Q:** Will drag 'n' drop ever become a way to rearrange misplaced launchers?

* **Q:** What effects does Latte Dock provide? Can launchers rotate, shake or dim when clicked?

* **Q:** Can you also create an effect to put the icon on fire when clicked?!?

* **Q:** How can someone shutdown *any* effect, so the icons do absolutely nothing when clicked?

* **Q:** So far so good, but wayland is the future. What the plans are on this?

* **Q:** When support for wayland is provided, will Latte Dock remove it's auto magical dependency of X11?

* **Q:** As of writing this F.A.Q. , what is the problem with Qt5.8?

* **Q:** Is there any other hickup or potential problem I should be careful of?

* **Q:** Are there any hopes and wishes for features from the Plasma upstream?

* **Q:** How often new versions will be released and what are your plans?

* **Q:** I am a complete newbie but I want to help you somehow. What can I do?

* **Q:** I know how to program. What can I do?

* **Q:** How can I get a crash backtrace ?

  **A:** 
  - Install **ddd**
  - Close Latte's instances by running the command:`killall -9 latte-dock`
  - Run on the terminal, the command: `ddd --gdb --debugger latte-dock` or for the advanced debug mode: `ddd --gdb --debugger latte-dock --debug --with-window --graphics --mask`
  - When it crashes, click `status` from the ddd's menu and then select `backtrace`
  - By reporting the backtrace to the developers, it might be useful in order to solve the issue

* **Q:** How can I install from the current master branch ?

  **A:** You can easily, download and instal from the last master branch by running a script with commands:
  - git clone https://github.com/psifidotos/Latte-Dock.git
  - cd Latte-Dock
  - sh install.sh


* **Q:** How to add an "History" applet to Latte-dock ?
  - Create a folder
  - drag it to the latte-dock as folder view
  - click with the right mouse button on the new applet
  - click on folder view setting
  - edit the `"specify a folder field"` with `"recentdocuments://"`
