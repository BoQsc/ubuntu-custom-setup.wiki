
# Gnome JavaScript Shell Source Code
* https://gitlab.gnome.org/GNOME/gnome-shell/tree/master/js
* [GNOME Shell UI Files](https://gitlab.gnome.org/GNOME/gnome-shell/tree/master/js/ui)
* [GNOME Shell Miscellaneous Files](https://gitlab.gnome.org/GNOME/gnome-shell/tree/master/js/misc)


## Panel customisation example
* https://github.com/Thoma5/gnome-shell-extension-bottompanel/blob/master/extension.js
* supposedly not working: https://github.com/sharat87/gnome-shell-bottom-panel/blob/master/extension.js
*  TaskBar by Zpydr

## Gnome JS Unofficial Reference
* https://wiki.gnome.org/Projects/GnomeShell/Extensions/StepByStepTutorial#knowingGnomeShell
* http://mathematicalcoffee.blogspot.com/2012/09/gnome-shell-javascript-source.html#workspacesView
* https://github.com/julio641742/gnome-shell-extension-reference/blob/master/REFERENCE.md#mainjs

## JavaScript Style Guide
https://wiki.gnome.org/Projects/GnomeShell/Gjs_StyleGuide

https://speakerdeck.com/ptomato/modern-javascript-in-gnome?
https://www.youtube.com/watch?v=n6d0qVXQCSI
https://2017.guadec.org/wp-content/uploads/2017/06/Philip-Chimento-GUADEC-2017-Modern-Javascript-in-GNOME.pdf

## New GJS Style Guide Lines 
https://gitlab.gnome.org/GNOME/gjs/wikis/Mapping

## First Extension Tutorial

https://github.com/p-e-w/argos

https://github.com/julio641742/gnome-shell-extension-reference/blob/master/tutorials/FIRST-EXTENSION.md
https://wiki.gnome.org/Projects/GnomeShell/Extensions

## UID Guidelines
https://wiki.gnome.org/Projects/GnomeShell/Extensions/UUIDGuidelines

# Latest News on GNOME
https://www.youtube.com/watch?v=ZieRpuT6B3k

# New Examples from the Gnome on Extensions:

https://gitlab.gnome.org/GNOME/gnome-shell-extensions



# Side notes

Paul W. Frields
Users should not write information directly into /usr, since this is an area reserved for vendor packaged software, so we don’t encourage this procedure. It’s better to package the extension and provide a local repo for it if needed. Also, there isn’t a benefit in having these in a compiled language. That would require client side build tools any time an extension is updated. This is precisely why the extensions are in Javascript.

https://fedoramagazine.org/awesome-gnome-extensions-developers/