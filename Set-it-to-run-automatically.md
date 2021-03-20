Ideally, the script is called from something with an interval of 60 seconds. That's why statusbars are easy choices, but there are many other options.

* [as a waybar module](https://github.com/hexive/sunpaper/wiki/as-waybar)
* [as a i3blocks module](https://github.com/hexive/sunpaper/wiki/as-i3blocks)
* [as an applet or shell extension](https://github.com/hexive/sunpaper/wiki/as-extension)
* [as a cron job](https://github.com/hexive/sunpaper/wiki/as-cron)
* [as a systemd service](https://github.com/hexive/sunpaper/wiki/as-systemd)

> Note: all of these methods work best if you ALSO find a way to call `sunpaper.sh -c` once each time your window manager starts -- in order to avoid some cache issues across restarts.