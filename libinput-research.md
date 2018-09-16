sudo mkdir xorg.conf.d
alt+f2 sudo gedit

```
Section "InputClass"
  Identifier "Good job"
  MatchDriver "libinput"
  MatchProduct "SynPS/2 Synaptics TouchPad"
  Option "AccelSpeed" "0.3"
EndSection
```