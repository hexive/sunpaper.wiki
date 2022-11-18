> **Animation with swww Mode depends on [swww](https://github.com/Horus645/swww) so make sure it's installed and working properly before activating this mode** 

Using SWWW with sunpaper will allow for smooth low memory animated transitions between images. Note: this is a Wayland-Only utility.

This mode also resolves the issue with a gray flash in Sway whenever changing wallpaper. (https://github.com/swaywm/sway/issues/3693)

This mode is an attempt to make dynamic wallpaper changes in sway more fluid.

***

Within the sunpaper.sh configuration file (in the sunpaper.sh script itself)

enable this mode with   
`swww_enable="true"`

swww takes two options for animation control the speed and smoothness of the transition between images: frame rate <1 to 255> and step <1 to 255>. 

You can set those in sunpaper like this:
'swww_fps="5"'
'swww_step="5"'