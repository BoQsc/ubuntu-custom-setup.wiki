Steam is x32 bits.
You are using x64 bits.

**Allow x32 packages to be downloaded**

```
sudo dpkg --add-architecture i386
sudo apt-get update
```

And open "Ubuntu Software" search for "Steam Installer" again.