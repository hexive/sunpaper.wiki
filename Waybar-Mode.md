> **Waybar Mode depends on [waybar](https://github.com/Alexays/Waybar) so make sure it's installed and working properly before activating this mode. It also optionally depends on [Font Awesome](https://fontawesome.com/) for the default icon.** 

Sunpaper has a special mode for use with sway/waybar. It displays an icon and sun times report as a tooltip.

![Waybar Tooltip](https://raw.githubusercontent.com/hexive/sunpaper/main/screenshots/waybar.jpg)

To activate Waybar mode call sunpaper within waybar with the --waybar flag. ([see the full waybar setup here](https://github.com/hexive/sunpaper/wiki/as-waybar)).

`sunpaper.sh --waybar`


You may then set the icon display in the configuration file as:   
`status_icon=""`