sudo mkdir xorg.conf.d
alt+f2 sudo gedit

**Removing quotes around integer or float will break Ubuntu and won't let it start.**

```
Section "InputClass"
  Identifier "Good job"
  MatchDriver "libinput"
  MatchProduct "SynPS/2 Synaptics TouchPad"
  Option "AccelSpeed" "0.3"
EndSection
```

## After testing:

```
Section "InputClass"
            Identifier "libinput touchpad disable-horiz-scrolling"
            MatchIsTouchpad "on"
            MatchDevicePath "/dev/input/event*"
            MatchDriver "libinput"
            # here add your option
            Option "HorizontalScrolling" "0"
            Option "AccelSpeed" "0.9"
	    Option "AccelerationNumerator" "6"
	    Option "AccelerationDenominator" "1"
	    Option "AccelerationThreshold" "4"
            Option "AccelSpeed" "-0.5"
EndSection
```
Every option except **HorizontalScrolling** gets unchanged according to `xinput --list-props 11`

My guess: All other options are overwritten by some programs after xorg starts up.
gnome-control-center

```
gsettings set org.gnome.desktop.peripherals.touchpad speed 1
```

