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

# Useful tools/scripts
The following are some of the useful tools/scripts that could help you in your droidian journey :
- [*ut-droidian-bootconverter*](https://github.com/thomashastings/ut-droidian-bootconverter ):  A shell script that converts Ubuntu Touch boot.img files to Droidian compatible ones. 
