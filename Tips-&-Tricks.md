----  tips and tricks for Latte ----

###  _Q: How to make Telegram indicators work with Latte?_  

  _**A:**_ you need the **libunity9** package installed and in Telegram desktop file at the command section: `env XDG_CURRENT_DESKTOP=unity`

_e.g._ `env XDG_CURRENT_DESKTOP=unity /home/john/bin/Telegram/Telegram -- %u`


###  _Q: How to add an "History" applet to Latte-dock ?_  

  _**A:**_
  - Create a folder
  - drag it to the latte-dock as folder view
  - click with the right mouse button on the new applet
  - click on folder view setting
  - edit the `"specify a folder field"` with `"recentdocuments://"`