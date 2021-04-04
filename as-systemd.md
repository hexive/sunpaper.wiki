
> Thanks to [/u/Dave77459](https://www.reddit.com/r/unixporn/comments/lt7dtq/oc_sunpaper_dynamic_wallpaper_timing_based_on/gp0z79b/) for sharing his systemd setup  
And thanks to github user frost10k for sharing this [updated configuration](https://github.com/hexive/sunpaper/issues/11) below:

If you try this you'll obviously need to adjust the paths below for your particular system. 


$HOME/.config/systemd/user/sunpaper.timer

```
[Unit]
Description=Run Sunpaper script to change wallpaper

[Timer]
OnCalendar=*:0/1
Unit=sunpaper.service

[Install]
WantedBy=default.target
```
 
$HOME/.config/systemd/user/sunpaper.service

```
[Unit]
Description=Sunpaper wallpaper changer
After=sunpaper_cache.service

[Service]
ExecStart=/opt/sunpaper/sunpaper.sh

[Install]
WantedBy=default.target
```

$HOME/.config/systemd/user/sunpaper_cache.service

```
[Unit]
Description=Clear Sunpaper cache on startup

[Service]
Type=oneshot
RemainAfterExit=no
ExecStart=/opt/sunpaper/sunpaper.sh -c

[Install]
WantedBy=default.target
```

#Don't use 'sudo'  
`systemctl --user daemon-reload`  
`systemctl --user enable --now sunpaper.timer sunpaper_cache.service`

Note:
    Since I've stored it in /opt it'll need 755 permissions to execute in user mode


***