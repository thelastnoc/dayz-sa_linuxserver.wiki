# 1. Preparation (autoinstall)
You will have to install some required packages.

(Read the guide first and be aware of what you are doing!)

Part of the script for wine: https://wiki.winehq.org/Download

### This script will install necessary packages and adds a new user: '_dayz_'

The auto installation will only work on Debian and Ubuntu. 
(you can download and edit the script though)

**Only wget installed?  (usually on Debian or Ubuntu)**
>wget -qN https://raw.githubusercontent.com/thelastnoc/dayz-sa_linuxserver/master/script/dayz_setup.sh && bash dayz_setup.sh`

**With curl use this. (e. g. archlinux)**
>curl -L https://raw.githubusercontent.com/thelastnoc/dayz-sa_linuxserver/master/script/dayz_setup.sh | bash`

Following packages (and their dependecies) will be installed.
* winehq-stable 
* xvfb 
* tmux 
* nano 
* htop 
* curl 
* wget
* psmisc
* lib32gcc1 
* libstdc++6 
* libstdc++6:i386

> the 'sudo su - dayz' command will switch you back to the 'dayz' user from any user with sudo privileges!

# 2. Load the DayZ Server Files
As the new user 'dayz', download the script to install steamcmd and serverfiles.

(enter the username for your steam account that owns DayZ!!!!)

> wget -qN https://raw.githubusercontent.com/thelastnoc/dayz-sa_linuxserver/master/script/dayzserver && bash dayzserver

The installation of steamcmd and the serverfiles starts automatically!
* update the script with './dayzserver us' to get fixes

# 3. Configure the Server and Start your own DayZ Server!
Now you can to edit the serverDZ.cfg (located in the serverfiles folder),

More information at: the [dayz-server-files-documentation](https://forums.dayz.com/topic/239635-dayz-server-files-documentation/)


The following command show you the config files to setup your server.
> ./dayzserver cfg


Now you should be able to start the server with _
(for the first start, read the output of the script) 
> ./dayzserver start

The 'console' command will show you the tmux session.
If you see the same as in the screenshot below, your server is running just fine!
> ./dayzserver console

**Information! Press "CTRL+b" then "d" to exit console.**
**Warning! Do NOT press CTRL+c to exit. It will shut down the Server!**

# 4. Ports Firewall Portforwarding

To access the Gameserver, specific Ports listed below have to be open/forwarded!

**for this part, you have to be root or can use sudo!**

* \> Game INBOUND 2302 udp
* \> Steam INBOUND 2304,27016 udp

For Iptables:
> sudo iptables -A INPUT -p udp -m udp -m multiport --dports 2302,2304,27016 -j ACCEPT

To keep these rules uppon restart, you need iptables-persistent.
> sudo apt install iptables-persistent -y

A prompt will ask you to save the current rules to a file.

# 5. Logfiles (location)

You can find the Logfiles under "serverfiles/logs" (folder will be created upon serverstart with -dologs parameters)

The server_console.log content is from the Game Console
To get the server_console.log, add this to the serverDZ.cfg
> logFile = "server_console.log";// Saves the server console log to a file in the folder with the other server logs

You also have to enable logs for the game through the start parameter (if not done yet)
> run ./dayzserver cfg
> type in 1 or script
> remove the # from the line with the logs to enable them

Following command will link the console logs to the location above. 
> ln -s ~/.wine64/drive_c/users/dayz/Local\ Settings/Application\ Data/DayZ/server_console.log ~/serverfiles/logs/server_console.log && ln -s ~/.wine64/drive_c/users/dayz/Local\ Settings/Application\ Data/DayZ/script.log ~/serverfiles/logs/script.log

# 6. Modifying the Mission

If you are up to modify the Mission, keep in mind that an update can overwrite the files!

**Make a copy of it and change whatever you want!**
> cp -r ~/serverfiles/mpmissions/dayzOffline.chernarusplus/ ~/serverfiles/mpmissions/mydayzmission.chernarusplus/

Don't forget to change the name in the serverDZ.cfg!!!
> class Missions
> {
> class DayZ
> {
> template="mydayzmission.chernarusplus"; // Mission to load on server startup. <MissionName>.<TerrainName>
> };
> };

Files that may be interesting for you (within the missionfolder):
* init.c
* db/globals.xml
* db/events.xml
* db/economy.xml
* db/types.xml