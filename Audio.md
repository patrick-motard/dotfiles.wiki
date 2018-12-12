## Polybar audio module

From polybar, you can control your audio. 

### Controls

- Left click on the icon to switch between headphones and speaker.
- Left click on the volume number to mute the current output.
- Scroll wheel up/down on the volume number to increase/decrease volume.
- Right click the volume number to open pavucontrol (a gui for pulseaudio)

### Modules

There are two polybar modules that help control audio:

##### pulsaudio-tail 

This module outputs the volume level (number) of the current output, (un)muting, and launching pavucontrol.

```
# ~/.config/polybar/config
[module/pulseaudio-tail]
type = custom/script
exec = ~/.local/bin/tools/pulseaudio-tail.sh
tail = true
click-right = exec pavucontrol &
click-left = mute_toggle
scroll-up = volume up 3
scroll-down = volume down 3
format-padding = 1
```

#### alsa-switch

This module is responsible for switching the output between headphones and speakers.

```
# ~/.config/polybar/config
[module/alsa-switch]
type = custom/script
click-left = ~/.local/bin/tools/polybar_alsa_module --switch
exec = ~/.local/bin/tools/polybar_alsa_module --mutefg "BF616A" --mutebg "88C0D0" --bg "88C0D0" --fg "3B4252"
tail = true
```


### How it works

