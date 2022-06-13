# Installing Droidian

* [Halium 9 devices](https://github.com/droidian-images/rootfs-api28gsi-all/blob/bullseye/README.md)
* [Halium 10 devices](https://github.com/droidian-images/rootfs-api20gsi-all/blob/bullseye/README.md) (WIP)

# Debugging tips:
When porting a new device, you might (will) encounter some issues.It's unlikely that everything will work fine at first boot, so strap in, read this [document](https://github.com/droidian/porting-guide/blob/master/debugging-tips.md).It will help you.  
# Post installation
## Resize rootfs

Once installed from the android recovery, Droidian's default rootfs size is 8gb.

It is possible to resize it from the android recovery running the following commands:

```
# e2fsck -f /data/rootfs.img
# resize2fs /data/rootfs.img 32G
```

_Replace 32 with the amount of gb you want_

Available storage amount can be checked with:

```
# df -h
```

## Default pin and password

The default user is **droidian** and the default password/pin is **1234**.
Password can be changed from King's Cross Terminal application or ssh (if droidian-devtools package is installed), by running:

```
$ passwd
```

Remember that you can currently only input numbers on the lockscreen, so choose your password wisely. 

## Connect to your device

If **droidian-devtools** package is installed, it is possible to connect to Droidian from another computer via SSH from wifi or [USB Network tethering](https://docs.halium.org/en/latest/porting/debug-build/usbnet.html).





