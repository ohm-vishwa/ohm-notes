```bash
#! /usr/bin/env bash

# audio wave
setsid -f kitty --title "ohm-catnip" --override background_opacity=0 --override font_size=1 --override foreground=#00ffff -e catnip -d mpv -dt 9 -bt 0 -n 2048 -f 0 -ch 1 -ct 0 -dn 
#setsid -f kitty --title "ohm-catnip" --override background_opacity=0 --override font_size=1 --override foreground=#00ffff -e catnip -d alsa_input.usb-352f_PD200X_Podcast_Microphone_214b206000000178-00.mono-fallback -dt 9 -bt 0 -n 2048 -f 0 -ch 1 -fg 161 -ct 0 -dn

# camera
setsid -f bash -c 'ffplay -vf "crop=min(in_w\,in_h):min(in_w\,in_h):(in_w-out_w)/2:(in_h-out_h)/2,scale=1080:1080" /dev/video0 || ffplay /dev/video0' >/dev/null 2>&1

sleep 2
CATNIP_ADDR=$(hyprctl clients -j | jq -r '.[] | select(.title | contains("ohm-catnip")) | .address')
WEBCAM_ADDR=$(hyprctl clients -j | jq -r '.[] | select(.class | contains("ffplay")) | .address')

# float
hyprctl dispatch "hl.dsp.window.float({ action = \"toggle\", window = \"address:$CATNIP_ADDR\" })"
hyprctl dispatch "hl.dsp.window.float({ action = \"toggle\", window = \"address:$WEBCAM_ADDR\" })"
# resize
hyprctl dispatch "hl.dsp.window.resize({ window = \"address:$CATNIP_ADDR\", x = 319, y = 90 })"
hyprctl dispatch "hl.dsp.window.resize({ window = \"address:$WEBCAM_ADDR\", x = 300, y = 300 })"
# disable decoration for catnip
hyprctl dispatch "hl.dsp.window.set_prop({ window = \"address:$CATNIP_ADDR\", prop = \"border_size\", value = \"0\" })"
hyprctl dispatch "hl.dsp.window.set_prop({ window = \"address:$CATNIP_ADDR\", prop = \"no_blur\", value = \"1\" })"
hyprctl dispatch "hl.dsp.window.set_prop({ window = \"address:$CATNIP_ADDR\", prop = \"no_shadow\", value = \"1\" })"
# webcam border red
hyprctl dispatch "hl.dsp.window.set_prop({ window = \"address:$WEBCAM_ADDR\", prop = \"active_border_color\", value = \"rgb(00ffff)\" })" && hyprctl dispatch "hl.dsp.window.set_prop({ window = \"address:$WEBCAM_ADDR\", prop = \"inactive_border_color\", value = \"rgb(00ffff)\" })"
# move
hyprctl dispatch "hl.dsp.window.move({ window = \"address:$WEBCAM_ADDR\", x = 3511, y = 304 })"
hyprctl dispatch "hl.dsp.window.move({ window = \"address:$CATNIP_ADDR\", x = 3501, y = 524 })"

hyprctl dispatch "hl.dsp.focus({ window = \"address:$CATNIP_ADDR\" })" && hyprctl dispatch "hl.dsp.window.bring_to_top()"
```