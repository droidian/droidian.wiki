# Useful tips
The following are some of the useful tips that could help you in your droidian journey :
## How to resize the rootfs?
NOTE: the larger the rootfs, the harder it will be to make a backup from it.
To resize rootfs, boot to TWRP, open Terminal under Advanced, and type the following commands:
```
 e2fsck -f /data/rootfs.img
 resize2fs /data/rootfs.img 16G
```
This will resize the rootfs to 16 GB.

## How to connect via SSH?
```
ssh droidian@10.15.19.82, the password is 1234
```
## Upgrading to Bookworm
If are currently on bullseye, to upgrade to bookworn followed the below mentioned steps:
1) Ensure your system is up-to-date (you can use the Software app)
2) Install the droidian-upgrade-bookworm package:
```
sudo apt install droidian-upgrade-bookworm
```
3) Fetch the new repositories:
``` 
sudo apt update
sudo apt upgrade 
```
4) Finally, do a standard dist-upgrade (note: it would be best doing this on-device):
```
sudo apt update
sudo apt dist-upgrade
```
5) Clean up and reboot
```
sudo apt clean
systemctl reboot
```
6) Once the system reboots, open the Software app, go to the Updates tab -> Search for updates again -> Install the remaining updates

# Useful tools/scripts

The following are some of the useful tools/scripts that could help you in your droidian journey :
- [*ut-droidian-bootconverter*](https://github.com/thomashastings/ut-droidian-bootconverter ):  A shell script that converts Ubuntu Touch boot.img files to Droidian compatible ones. 

# Useful Apps:
- [*Darkflip*](https://github.com/thomashastings/darkflip) : An app similar to  GNOME Tweaks for Phosh (a gsettings wrapper with yad)
