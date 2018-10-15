## Enable multiverse packages


https://askubuntu.com/a/173562
```

# However, that it's aggressive -- all deb multiverse repos will be added, even those that are for building from src.
sudo sed -i "/^# deb .* multiverse$/ s/^# //" /etc/apt/sources.list; sudo apt-get update

# To leave those out, add a space after "deb", so we have:
sudo sed -i "/^# deb.*multiverse/ s/^# //" /etc/apt/sources.list; sudo apt-get update
```
Another option available for newer releases of Ubuntu:
```
sudo apt-add-repository multiverse && sudo apt-get update
```


## install ubuntu copyrighted software/restricted extras
* sudo apt-get update && sudo apt-get -y install ubuntu-restricted-extras

more about it https://askubuntu.com/questions/171026/how-to-install-all-existing-media-codecs