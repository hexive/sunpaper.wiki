1. Add this line to your startup applications in your main sway config file.    
`exec /path/to/sunpaper.sh -c && /path/to/sunpaper.sh`

2. Comment out or remove the line in your config that is currently setting wallpaper

### as a waybar module

3. Add to waybar/config:

with a status bar icon and sun time report on tooltip with [waybar mode](https://github.com/hexive/sunpaper/wiki/Waybar-Mode):
```
"custom/sunpaper": {
  "exec": "/path/to/sunpaper.sh --waybar",
  "interval": 60,
  "return-type": "json"
}
```

or to just run quietly with nothing shown on the bar
```
"custom/sunpaper": {
  "exec": "/path/to/sunpaper.sh", 
  "interval": 60,
  "tooltip": false
}
```