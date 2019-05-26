# Download & Installation

## Windows

Make sure you have installed a recent version of Pidgin before attempting to install the plugin. Check out <https://pidgin.im/> to get the latest version.

You can either download a stable release of the plugin or use a nightly build at your own risk.

### Stable

You can find the latest stable release [here](https://github.com/fcwill/fchat-pidgin/releases/latest). This comes with an installer, so simply download fchat-pidgin-setup.exe and run it. Everything should work out of the box and once you are done you can start Pidgin and enter your account settings.

### Nightly

You can get the latest binary build [here](https://voraffinity.de/zeug/pidgin/fchat-pidgin/). Just download [flist\_win32\_latest.dll](http://voraffinity.de/zeug/flist/fchat-pidgin/flist_win32_latest.dll) from the left column and [libjson-glib-1.0.dll](http://voraffinity.de/zeug/flist/fchat-pidgin/libjson-glib-1.0.dll).

__Warning__: Nightly builds are highly experimental. There will be bugs which might crash Pidgin or melt your face. Use at your own risk.

After reading the warning and downloading the files, move flist\_win32\_latest.dll into your Pidgin's plugin folder (e.g. _C:\Program Files (x86)\Pidgin\plugins_)  and libjson-glib-1.0.dll into Pidgin's main directory (e.g. _C:\Program Files (x86)\Pidgin_).


## Ubuntu Linux - Pre-built packages

We provide pre-build Ubuntu packages for current releases of Ubuntu.

You can find the exact list of supported versions and their build status on https://launchpad.net/~vobe/+archive/ubuntu/fchat-pidgin

In order to install the plugin on Ubuntu, run the following commands in a terminal
```
sudo add-apt-repository ppa:vobe/fchat-pidgin
sudo apt-get update
sudo apt-get install fchat-pidgin
```

Restart Pidgin if it was already running, and you should be able to add a F-List account.

For now, we only provide packages for stable versions.
