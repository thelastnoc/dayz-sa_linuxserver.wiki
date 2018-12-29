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