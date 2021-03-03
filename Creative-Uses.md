## Creative uses

Some sunpaper users have passed along tips/tricks that they've used in their setups that I'm happy to share here. Maybe something will inspire you or be useful along the way.


## External config file

It can be difficult to keep sunpaper updated with the configuration settings in the same file as the script. You can now, optionally, keep your configuration settings at ~/.config/sunpaper/config 

- See [jso8910 - Suggestion: Add a configuration file](https://github.com/hexive/sunpaper/issues/3)


## Building sunwait dependency

If you need to build the sunwait dependency from the [github source](https://github.com/risacher/sunwait) 

- See [testuser73847  - Sunwait build process](https://www.reddit.com/r/unixporn/comments/lt7dtq/oc_sunpaper_dynamic_wallpaper_timing_based_on/gp6etrc/)


## Building wallutil dependency

[Wallutil has good documentation](https://github.com/xyproto/wallutils) for installing or building the program.

Sunpaper only uses one of the [wallutil](https://github.com/xyproto/wallutils) utilities `setwallpaper` so, if you prefer, instead of building the whole package you can just get that one utility with Go 1.11 or later:
```
go get -u github.com/xyproto/wallutilsthe/cmd/setwallpaper`
```

## Symbolic link to the current theme

Change the wallpaper theme with symbolic link instead of editing the configuration file directly. 

- See [hathawaydave - Suggestion: symbolic link to the current theme](https://github.com/hexive/sunpaper/issues/2)


## Faded cross transitions

A python fork of Sunpaper with faded transitions

- See [https://github.com/sohxm7/liwe](https://github.com/sohxm7/liwe)



