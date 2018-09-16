https://superuser.com/questions/1226073/xinput-settings-have-no-effect-on-my-mouse-and-or-touchpad-and-are-also-not-pers/1226226#1226226


https://wiki.archlinux.org/index.php/xorg
http://www.fepede.net/blog/2017/04/gnome_shell_extension_xorwayland/

> How to know whether Wayland or X11 is being used?

> on X11 systems:

> $ echo $XDG_SESSION_TYPE
> x11
> on some wayland system:

> $ echo $XDG_SESSION_TYPE
> wayland


***


> Obtain the session ID to pass in by issuing:

> loginctl
> Then:

> loginctl show-session <SESSION_ID> -p Type
> Use the one corresponding to your user name.

> Refer to: https://fedoraproject.org/wiki/How_to_debug_Wayland_problems

> So, for me it is:

> $ loginctl show-session 2 -p Type                                                  
> Type=wayland