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