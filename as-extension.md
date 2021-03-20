If your window manager uses applets or shell extensions, you may be able to find a launcher that allows you to call a script on an interval.

In Cinnamon, for example, you could use the [CommandRunner](https://cinnamon-spices.linuxmint.com/applets/view/226) applet to call sunpaper.sh once a minute (thanks reddit user [bravesentry](https://www.reddit.com/r/linux/comments/m7qsv2/wallpaper_changer_with_live_weather_moon_phases/grl5mbp/?utm_source=reddit&utm_medium=web2x&context=3) for the find)


***

If you use this method, I'd also recommend finding a way to call `sunpaper.sh -c` once each time your window manager starts, to avoid any issues with cache on restart.