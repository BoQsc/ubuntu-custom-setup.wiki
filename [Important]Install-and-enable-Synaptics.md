

I had the same problem and basically solved it by following Ryko's advice.
```
sudo apt install xserver-xorg-input-synaptics
```
... did the trick. I didn't uninstall libinput like Pilot6 said and libinput is still happily handling my keyboard, etc.



Turns out, to enable the touchpad, one has [to copy a reference Xorg config snippet:](https://fedoraproject.org/wiki/How_to_enable_touchpad_click#Other_window_managers)
```
cp /usr/share/X11/xorg.conf.d/50-synaptics.conf /etc/X11/xorg.conf.d/50-synaptics.conf
```
In addition, one can modify the file to set default options for tapping and scrolling.