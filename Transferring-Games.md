## Via The Network
You can transfer games wirelessly via the SMB share using the path `\\<PI_IP_ADDRESS>\share` on windows or `smb://<PI_IP_ADDRESS>/share` on mac/linux

![Accessing SMB](https://raw.githubusercontent.com/georgewoodall82/psx-pi-smbshare-updated/main/Assets/smbshare.PNG)

Use the command `ifconfig` on the Raspberry Pi to get the IP Address

## Via USB
psx-pi-smbshare also supports placing games on a USB

The USB can be in many formats, including `ntfs`, `fat32`, `exfat`, `btrfs` but i recommend `exfat` the most.

Just move the games across to the correct folders (`DVD`, `CD` folders are for PS2 games) and plug it in.

You can unplug the USB at any time while everything is running, and change it to another USB. Just press refresh in OPL.