Things not working as expected? Here are some things to try:

## Wallpaper not showing?

### Clear the cache
Sunpaper writes some cache files so wallpaper isn't set every time the script is called. If you change configuration options or just want to force a wallpaper reload clear the cache and then call the script again:  

`./sunpaper.sh -c`  
then
`./sunpaper.sh`

### Check if setwallpaper works on the command line
I choose the setwallpaper utility for sunpaper because it supports setting wallpaper across distro/window manager/x/wayland. Most of the time it 'just works' but it also isn't perfect.

Check to see if this command in your terminal sets a wallpaper successfully:  
`setwallpaper /path/to/any/background/image.jpg`

`feh` and `imlib2` are optional dependencies (especially useful in i3) so you could try installing those to see if it makes a difference.

If all else fails, their docs are pretty good -- maybe you see something there that helps get it working:  
https://github.com/xyproto/wallutils

