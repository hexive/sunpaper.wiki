Cron can be a fickle beast ... good luck!

It's probably a good idea to first remove any relative paths in your sunpaper.sh config file for good measure.

So change:   
`wallpaperPath="$HOME/sunpaper/images/The-Desert"`  
`cachePath="$HOME/.cache"`

to something like: 
`wallpaperPath="/home/path/to/sunpaper/images/The-Desert"`  
`cachePath="/home/path/to/.cache"`

Here's a writeup about how to use Cron to call a script every minute:  
[https://linuxhint.com/run_cron_job_every_minute/](https://linuxhint.com/run_cron_job_every_minute/)

In addition to the cron setup, you'll ALSO need to set `sunpaper.sh -c` to run ONCE every time your window manager loads to prevent weird cache behavior between restarts.