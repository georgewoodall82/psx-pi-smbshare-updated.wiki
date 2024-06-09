# Setup Open PS2 Loader
## Requirements
* Playstation 2 running a [recent release of Open Playstation Loader](https://github.com/ps2homebrew/Open-PS2-Loader/releases)

## Setup
1. Connect the Raspberry Pi directly to the PS2 using an Ethernet cable
2. Boot Open Playstation Loader and select "Settings" => "Network Config".
Ensure that the following options are set:
```
 Ethernet Link Mode = Auto
 PS2 
     IP address type = Static
     IP address = 192.168.2.2
     Mask = 255.255.255.0
     Gateway = 192.168.2.1
     DNS Server = 1.1.1.1
 SMB Server
     Address Type = IP
     Address = 192.168.2.1
     Port = 445
     Share = share
     Password = <not set>
```
The image shows 8.8.8.8 as the DNS server, however 1.1.1.1 is recommended

![Image of the options](https://github.com/georgewoodall82/psx-pi-smbshare-updated/raw/main/Assets/PS2-OPL-settings.png)

3. Go back, goto the section "Settings" and set "ETH Device Start Mode" to "Auto"
4. Save Config
5. Restart OPL

**If you get a 300 error, ensure that you are running a [recent release of Open Playstation Loader](https://github.com/ps2homebrew/Open-PS2-Loader/releases)**