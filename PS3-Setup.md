## MultiMAN Setup
### Requirements
* Playstation 3 running a [recent release of MultiMAN](http://store.brewology.com/ahomebrew.php?brewid=24)

### Setup
1. Connect the pi ethernet port into the ethernet port of the PS3

2. In the PS3 XMB select "Settings" => "Network Settings" => "Internet Connection Settings" and configure to connect using the ethernet connection as follows:

"Internet Connection Settings" => "Custom" => "Wired" => "Auto-Detect" => "Manual"

     IP Address = 192.168.2.2
     Subnet Mask = 255.255.255.0
     Default Router = 192.168.2.1
     Primary DNS = 1.1.1.1
     Secondary DNS = <leave blank or use your home router ip address>
"Automatic" => "Do Not Use" => "Enable"

3. Launch MultiMAN

4. Select "Settings" => "Network Servers"

5. Configure using the IP Address '192.168.2.1' (IP to the SMB Share) and Port '38008' (default)

6. You should see new section for the network server under 'Photos' / 'Music' / 'Video' / 'Retro' and a new location to copy games to when using copy ISO in the 'Games' menu.

PS3 Games backed up to the network server can be found and loaded from the "Games" menu in MultiMAN. PS1, PS2, and PSP games can be found and loaded from "Retro" => "PSONE" "PS2" OR "PSP"
PS2 backups must be loaded from the HDD but can be copied directly to the SMB server.