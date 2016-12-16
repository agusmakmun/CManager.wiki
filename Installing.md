Using CManager in Arch Linux
=========================

Run the following commnad:

    sudo pacman -S rxvt-unicode python2-pip git wpa_supplicant dhclient

Replace python3 with python2 in /usr/bin

    sudo ln -sf /usr/bin/python2 /usr/bin/python

Clone CManager from git

    cd ~ && git clone https://github.com/agusmakmun/CManager

Install CManager

    sudo python setup.py install

Configuration Setup

    sudo cmanager configure

## SCREENSHOT! ##

![Archlinux info](http://i.imgur.com/fSbDgpH.png)

![CManager main](http://i.imgur.com/TCsq76K.png)

![Wireless scan](http://i.imgur.com/xws8lOw.png)