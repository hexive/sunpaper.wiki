## Dependencies

Make sure these utilities are already installed. Depending on your distro they may be available within community repositories. If not, these are [both pretty easy to build](https://github.com/hexive/sunpaper/wiki/Creative-Uses#building-sunwait-dependency) from github source.

1. [sunwait](https://github.com/risacher/sunwait)
2. [wallutils](https://github.com/xyproto/wallutils) (for `setwallpaper`)

**(Optionally)**

3. [pywal](https://github.com/dylanaraps/pywal) (optionally, for pywal color scheme changes)
4. [font awesome](https://fontawesome.com) (optionally, for waybar status icon)


## Install

`git clone https://github.com/hexive/sunpaper`

> NOTE: The Wallpaper image files in sunpaper/images are quite large (165MB+ total), so if bandwitdh is a concern you could also just grab the sunpaper.sh script and an individual folder for the theme you want.

1. put sunpaper.sh wherever you want it.
2. make it executable:`chmod +x sunpaper.sh`
3. put the wallpaper folders from sunpaper/images/ wherever you want them.
4. edit sunpaper.sh to set some configuration options ([see wiki](https://github.com/hexive/sunpaper/wiki/2-Configure))
5. test it out `./sunpaper.sh` ([see wiki](https://github.com/hexive/sunpaper/wiki/3-Test-it))
6. automate it from a statusbar or cron or systemd etc ([see wiki](https://github.com/hexive/sunpaper/wiki/4-Set-it-to-run-automatically))