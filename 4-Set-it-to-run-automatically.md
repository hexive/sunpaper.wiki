## Set it to run automatically

Ideally, the script is called from something with an interval of 60 seconds. That's why statusbars are easy choices, but there are many other options.

![Waybar Tooltip](https://raw.githubusercontent.com/hexive/sunpaper/main/screenshots/waybar.jpg)


### as a waybar module

Add to waybar/config:

with a status bar icon and sun time report on tooltip as shown above:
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

Add this line to your startup applications in your main sway config file.    
`exec /path/to/sunpaper.sh -c && /path/to/sunpaper.sh`


### as a i3blocks module

Add to i3blocks.conf
```
[sunpaper]
command=/path/to/sunpaper.sh
interval=60
```

Add this line to your startup applications in your main i3 config file.  
`exec /path/to/sunpaper.sh -c && /path/to/sunpaper.sh`


### as a cron job

[Crontab setup to call a script every minute](https://linuxhint.com/run_cron_job_every_minute/)


### as a systemd service

(thanks to /u/Dave77459 for sharing his systemd setup)

If you try this you'll obviously need to adjust the paths below for your particular system. 

> Note: setwallpaper uses a lot of environment variables to decide how to best set your paper -- so if things aren't working out of the box, you may need to fine-tune your override.conf for your specific setup.


/etc/systemd/system/sunpaper.timer
```
[Unit]
Description=Run sunpaper script to change wallpaper 

[Timer]
OnCalendar=*:0/1
 
[Install]
WantedBy= sunpaper.service

```

/etc/systemd/system/sunpaper.service
```
[Unit]
Description=sunpaper wallpaper changer

[Service]
User=dave
Group=dave
ExecStart=/home/dave/path/to/sunpaper.sh

[Install]
WantedBy=default.target
```

/etc/systemd/system/sunpaper.service.d/override.conf
```
[Service]
Environment=DISPLAY=:1
Environment=HOME=/home/dave/
```

Relaod systemd daemon:  
`systemctl daemon-reload`

Start it up with:  
`systemctl start sunpaper.timer`

Enable it always with:  
`systemctl enable sunpaper.timer`