https://askubuntu.com/questions/20298/how-to-make-xinput-settings-persist-after-devices-are-unplugged-replugged-and/948459#948459

# https://help.ubuntu.com/community/SynapticsTouchpad
## List input devices
xinput list

## Device test
xinput will start tracking mouse movement. 
* xinput --test 11

## Print device settings
xinput --watch-props 11

## Change Device Accel Profile (274) to zero profile
sudo xinput --set-prop 11 274 0
* more information: http://yurizubuntu.blogspot.com/2009/10/enhance-pointer-precision-ubuntu.html

## Pressure motion disable http://manpages.ubuntu.com/manpages/bionic/man4/synaptics.4.html
xinput --set-prop 11 303 0, 0

more information: https://www.x.org/wiki/Development/Documentation/PointerAcceleration/

# Synaptics Fingers
* **Default settings:** Synaptics Finger (279):	25, 30, 0
* sudo xinput --set-prop 11 "Synaptics Finger" 35, 40, 0

more information: 
* https://blog.laimbock.com/2014/11/23/howto-fix-a-too-sensitive-touchpad-on-linux/
* https://www.x.org/archive/X11R7.5/doc/man/man4/synaptics.4.html


### If problems persist:
Use dconf editor to edit gsettings:

* /org/gnome/desktop/peripherals/mouse accel-profile flat
* /org/gnome/desktop/peripherals/mouse speed -1
* /org/gnome/desktop/peripherals/touchpad
* /org/gnome/desktop/peripherals/touchpad speed -0.4

## The problem that was detected recently
### single finger touch sensitivity

* After moving towards place you want to click
* Moving your finger slowly up - will slide the mouse pointer.
* Thus lead to misclicking 