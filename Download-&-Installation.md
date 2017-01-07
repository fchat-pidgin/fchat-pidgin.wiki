# Download & Installation
Make sure you have installed a recent version of Pidgin before attempting to install the plugin. Check out <https://pidgin.im/> to get the latest version.

You can either download a stable release of the plugin or use a nightly build at your own risk.

## Windows

### Stable

You can find the latest stable release [here](https://github.com/fcwill/fchat-pidgin/releases/latest). This comes with an installer, so simply download fchat-pidgin-setup.exe and run it. Everything should work out of the box and once you are done you can start Pidgin and enter your account settings.

### Nightly

You can get the latest binary build [here](http://beam.to/fchat-pidgin). Just download [flist\_win32\_latest.dll](http://voraffinity.de/zeug/flist/fchat-pidgin/flist_win32_latest.dll) from the left column and [libjson-glib-1.0.dll](http://voraffinity.de/zeug/flist/fchat-pidgin/libjson-glib-1.0.dll).

__Warning__: Nightly builds are highly experimental. There will be bugs which might crash Pidgin or melt your face. Use at your own risk.

After reading the warning and downloading the files, move flist\_win32\_latest.dll into your Pidgin's plugin folder (e.g. _C:\Program Files (x86)\Pidgin\plugins_)  and libjson-glib-1.0.dll into Pidgin's main directory (e.g. _C:\Program Files (x86)\Pidgin_).


## Linux

Before you install either the stable or nightly version, you need to install the `json-glib` library

For Debian and Ubuntu systems
```
sudo apt-get install libjson-glib-1.0-0
```

For Fedora systems (as root)
```
yum install json-glib
```
### Stable

You can find the latest stable release [here](https://github.com/fcwill/fchat-pidgin/releases/latest). Download flist.so and put it into ~/.purple/plugins/flist.so (e.g. _/home/yourusername/.purple/plugins_). Make sure that your distribution's package for json-glib is installed.

__TODO__ Debian package

### Nightly

You can get the latest binary build [here](http://beam.to/fchat-pidgin). There are two versions, one compiled for Pidgin and one for libpurple only. Most users will want to download the first one [here](http://voraffinity.de/zeug/flist/fchat-pidgin/flist_linux64_latest.so), experienced users can get the latter [here](http://voraffinity.de/zeug/flist/fchat-pidgin/flist_alt_linux64_latest.so).

Download the library and put it into ~/.purple/plugins/flist.so (e.g. _/home/yourusername/.purple/plugins_).

Make sure that your distribution's package for json-glib is installed.

### Building

Prerequisites (on Debian-like systems)

    aptitude install build-essential make pidgin-dev libjson-glib-dev

To build the plugin for Pidgin, run :

    make 
    
To build the plugin for other libpurple clients (Finch, Spectrum 2, Minbif, Bitlbee), run :
    
    make FLIST_PURPLE_ONLY=1

Then run `make install` as root to install the plugin in the system-wide plugin directory, or simply copy the `flist.so` file in `~/.purple/plugins`

### Cross Compilation

Prerequisites (on Debian-like systems)

    apt-get install gcc-mingw-w64-i686 make

Run `make prepare_cross` to fetch the dependencies you need to build a 32-bit Windows version of the plugin from Linux.

Then, run

    make libflist.dll
