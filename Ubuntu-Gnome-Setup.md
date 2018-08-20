# Gnome Dconf

https://askubuntu.com/questions/15262/graphical-editor-for-gsettings-dconf/15438#15438

There's dconf-editor from the dconf-tools package, which is the equivalent to gconf-editor.

To install it, do this command

sudo apt-get install dconf-tools

## Customize Gnome Dash

```
gsettings set org.gnome.shell.extensions.dash-to-dock show-apps-at-top true
gsettings set org.gnome.shell.extensions.dash-to-dock show-show-apps-button false
```

https://medium.com/@amritanshu16/move-show-applications-button-to-top-of-the-dock-in-ubuntu-17-10-5530beeaeef2

## Installing Firefox extension for a quick integration with Gnome exntensions

https://askubuntu.com/questions/73474/how-to-install-firefox-addon-from-command-line-in-scripts 

## Installing Custom Gnome Taskbar
https://extensions.gnome.org/extension/584/taskbar/

#Turning off Gnome Edge Tiling
https://askubuntu.com/questions/907797/how-to-turn-off-sticky-edges-in-ubuntu-gnome

gsettings set org.gnome.shell.overrides edge-tiling false

# Enable mouse while typing
gsettings set org.gnome.desktop.peripherals.touchpad disable-while-typing false
 
