1. Add this line to your startup applications in your main sway config file.    
`exec /path/to/sunpaper.sh -c && /path/to/sunpaper.sh`

2. Comment out or remove the line in your config that is currently setting wallpaper


### as a i3blocks module

3. Add to i3blocks.conf
```
[sunpaper]
command=/path/to/sunpaper.sh
interval=60
```