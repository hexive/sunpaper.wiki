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

### Is something else already setting the wallpaper?

Maybe you have a program or process that is already setting the wallpaper and that's the source of the conflict. You can use the pkill command to kill the process while you test sunpaper.

For example on sway, maybe `swaybg` is running. You can terminate it with:  
`pkill swaybg`

Maybe you tried the oguri mode and that's still running?  
`pkill oguri`

Or feh?  
`pkill feh`


***

## Sunrise / Sunset times seem off?

Make sure your latitude and longitude is set correctly in the configuration:  
https://github.com/hexive/sunpaper/wiki/Configure

Run the script with the --report flag to verify those times match your known local sunrise/sunset:  
`./sunpaper -r` 

***

## Automation not working as expected?

The sunpaper daemon `sunpaper.sh -d` is the easiest way to automate the use of the script, but you can also use other methods. Pretty much any process that will call the script every 60 seconds or so will work. For example, 

  * [as a waybar module](https://github.com/hexive/sunpaper/wiki/as-waybar)
  * [as a i3blocks module](https://github.com/hexive/sunpaper/wiki/as-i3blocks)
  * [as an applet or shell extension](https://github.com/hexive/sunpaper/wiki/as-extension)
  * [as a cron job](https://github.com/hexive/sunpaper/wiki/as-cron)
  * [as a systemd service](https://github.com/hexive/sunpaper/wiki/as-systemd)

***

## Maybe my code is a buggy mess and that's the problem.

That wouldn't surprise me at all. Open a github issue and I'm happy to troubleshoot with you until you get it working. Maybe in the process we can make it better for the next person.

