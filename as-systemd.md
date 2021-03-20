
(thanks to [/u/Dave77459](https://www.reddit.com/r/unixporn/comments/lt7dtq/oc_sunpaper_dynamic_wallpaper_timing_based_on/gp0z79b/) for sharing his systemd setup)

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


***

If you use this method, I'd also recommend finding a way to call `sunpaper.sh -c` once each time your window manager starts, to avoid any issues with cache on restart.