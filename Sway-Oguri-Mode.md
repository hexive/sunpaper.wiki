> **Sway/Oguri Mode depends on [oguri](https://github.com/vilhalmer/oguri) so make sure it's installed and working properly before activating this mode** 

Sway has a [known issue](https://github.com/swaywm/sway/issues/3693) where the background flashes gray with every wallpaper change. This issue causes a lot of annoying choppiness during wallpaper transition for dynamic wallpapers.

Oguri is primarily a utility for animated wallpapers, but since it uses an IPC it allows for very smooth changes to static wallpapers within sway.

This mode is an attempt to make dynamic wallpaper changes in sway more fluid.


***

To get started, we'll need to make a few changes to your Oguri configuration file:

~/.config/oguri/config

```
[output *]
image=/path/to/sunpaper/screenshots/sway-gray.png
filter=nearest
scaling-mode=fill
anchor=center
```

1. Make sure your `[output *]` line uses * or Sunpaper won't be able to change the images on your screen.

This second change is optional, but I like it. When the Oguri socket is first initialized it will display the image in its configuration file for a second or so before Sunpaper displays the first dynamic image (there's no workaround for this). 

2. Set a default image in the oguri configuration that is the same color as the default sway background. 

`image=/path/to/sunpaper/screenshots/sway-gray.png`

you can find this `.png` in the [/sunpaper/screenshots/sway-gray.png](https://github.com/hexive/sunpaper/blob/main/screenshots/sway-gray.png) directory.

***
Within the sunpaper.sh configuration file (in the sunpaper.sh script itself)

enable this mode with   
`oguri_enable="true"`

set the location of your oguri configuration file here  
`oguri_config="$HOME/.config/oguri/config"`

oguri takes three options for wallpaper display fill | tile | stretch  
`wallpaperModeOguri="fill"`