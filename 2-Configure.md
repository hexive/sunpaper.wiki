Sunpaper takes a few configuration options available by editing the sunpaper.sh file directly:


## Basic Configuration

Set your latitude and longitude for your current location. If you aren't sure you can get these numbers from places like [latlong.net](https://www.latlong.net/) or even google maps.

Make sure your latitude number ends with N  
`latitude="38.9072N"`

and longitude ends with W  
`longitude="77.0369W"`

Set the full path to the location of the sunpaper/images:  
`wallpaperPath="$HOME/sunpaper/images/The-Desert"`

Set what mode your wallpaper is displayed.  
Options include: stretch | center | tile | scale | zoom | fill  
`wallpaperMode="scale"`

Sunpaper writes some cache files to keep track of persistent variables. Set a different location for these or just leave it as the default.
`cachePath="$HOME/.cache"`


***
The rest of these are for optional display modes.

## Darkmode

You may use the script to trigger a darkmode on your desktop or any other actions you want to preform on day / night. This feature is disabled by default but you can enable it like:  
`darkmode_enable="true"`

If darkmode is enabled, use these two lines to set the the external command to run on day / night.  
`darkmode_run_day=""`  
`darkmode_run_night=""`  

For example:  
`darkmode_run_day="/path/to/switch.sh light"`  
`darkmode_run_night="/path/to/switch.sh dark"` 


## Waybar Mode

If you are using --waybar mode you may set the icon display for that here.  
`status_icon=""`


## Pywal Mode

Sunpaper can call pywal to set a new color scheme based on the wallpaper for each image change. Enable this mode with:   
`pywalmode_enable="true"`

If you like to use pywal with specific options you may set them here:  
`pywal_options=""`

for example to prevent reload and use a custom color backend:  
`pywal_options="-e --backend [colorthief]"`

Set pywal options that will be used only during the DAY or NIGHT:  
pywal_options_day=""  
pywal_options_night=""  

For example to use pywal light themes during the day:  
`pywal_options_day="-l"` 

Some pywal options like themes would be in conflict with setting colors by image. If you wish to use pywal themes, set these to false to disable setting colors by image.  
`pywal_image_day="true"`  
`pywal_image_night="true"`  


## Manual Offsets

The timing of wallpaper changes is also configurable with human-readable relative time statements, if you can make sense of the bash--take a look at the `get_suntimes()` function. By default, most of the day/night is represented with a single wallpaper image, but then there is a flurry of activity within 1.5 hours of both sunrise/sunset.

