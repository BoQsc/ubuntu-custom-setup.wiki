https://extensions.gnome.org/extension/949/bottompanel/

* gsettings set org.gnome.shell enabled-extensions "'[desktop-icons@csoriano]"'
* gsettings list-recursively org.gnome.shell
* gsettings get org.gnome.shell enabled-extensions
* gsettings set org.gnome.shell enabled-extensions "['desktop-icons@csoriano']"
*  gsettings set org.gnome.shell enabled-extensions "['desktop-icons@csoriano', 'test']"
* Gnome extensions folder: /usr/share/gnome-shell/extensions
* Appending get array from gsettings, convert array, append new value, and set with gsettings.
https://gist.github.com/okelet/8056cf0d1514c375cbbab152ff2431a1


# Another way to reload extension:
* gnome-shell-extension-tool --reload-extension=RELOAD

# Enable Machine Extensions
https://help.gnome.org/admin/system-admin-guide/stable/extensions-enable.html.en