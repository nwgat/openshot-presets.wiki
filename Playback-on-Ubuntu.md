**with mpv**

* `sudo add-apt-repository "deb http://ppa.launchpad.net/mc3man/mpv-tests/ubuntu trusty main"`
* `sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys ED8E640A`
* `sudo apt-get update && sudo apt-get install mpv`
* `mpv yourfile.mkv`

**with videolan (vlc)**

* `sudo add-apt-repository ppa:videolan/stable-daily`
* `sudo apt-get update && sudo apt-get install vlc`

**with totem**

* `sudo apt-get install gstreamer0.10-plugins-base gstreamer0.10-plugins-ugly gstreamer0.10-plugins-bad`