
### What is Droidian?
 Droidian is a GNU/Linux distribution based on top of Mobian, a Debian-based distribution for mobile devices. The goal of Droidian is to be able to run [Mobian](https://mobian-project.org/) on Android phones.This is accomplished by using well-known technologies such as libhybris and [halium](https://halium.org/).Drodian is a downstream Mobian derivative

### What is Halium?
 Halium is the collaborative project to unify the Hardware Abstraction Layer for projects which run GNU/Linux on mobile devices with pre- installed Android.

### How different is Droidian from Mobian ? Aren't they same?
 Droidian uses the Halium container in combination with libhybris to use Android drivers in a Linux userspace. On the other hand, Mobian uses fully open source drivers and a mainline kernel to achieve the same outcome

### What makes Droidian different from Ubuntu touch ?
 Droidian uses Debian (Originally Mobian) as a base and It can be treated as a desktop operating system modified to run on Android devices.
 While Ubuntu Touch is built as a GNU/Linux operating system with user friendliness in mind.

### Which device is the best to give Droidian a try? 
Have a look at the list of [officially supported devices](https://devices.droidian.org/devices/).

### Can i run Droidian on my phone?
 The list of devices that can run Droidian and the instruction to install them can be found at [devices.droidian.org](https://devices.droidian.org/)</a>

### My device is not listed at devices.droidian.org. What should i do now?
 If you do not find you device listed and you devices has a GSI based halium 9/10 based port already available, you can download the rootfs and install instruction from the readme files from links mentioned below :
- [Android 9 (API28) official](https://github.com/droidian-images/droidian/releases)
- [Android 10 (API29) official](https://github.com/droidian-images/droidian/releases)
- [Android 11 (API30) official](https://github.com/droidian-images/droidian/releases)

### Can an Ubuntu touch devices run Droidian ?
 Droidian based on Mobian and utilizes halium to interact Android devices, since Ubuntu touch also utilizes halium, if a device has been ported to Ubuntu Touch using halium 9 or 10, it is likely that it can run Droidian with minimal changes.

### Why does Droidian use the Android kernel? Why not mainline linux kernel ?
We rely on the Android Linux kernel and drivers to make the phone work. This is the reality in the world of Android hardware.Mobian uses mainline linux kernel.

### Can I run Android applications in Droidian?
Yes, Waydroid can provide a pretty much complete Android experience. Use [this](https://docs.waydro.id/usage/install-on-desktops) tutorial to install it. Alternatively, there's also [an application](https://github.com/thomashastings/waydroid-companion) to manage Waydroid.

### Can I run Flatpak applications on Droidian?
Yes.The install instructions can be found [here](https://flatpak.org/setup/Debian)

Some applications may require a specific argument to be passed to run properly:
```
--env=LD_LIBRARY_PATH=/usr/lib/aarch64-linux-gnu/libhybris:/vendor/lib64:/system/lib64:/usr/lib --env=LD_PRELOAD=
```

### Can I run KDE or Plasma Mobile?
No.Not as of now.

### How to resize the rootfs?
for instructions refer the [link](https://github.com/droidian/droidian/wiki/Some-useful-tips-and-scripts#how-to-resize-the-rootfs)

### How to connect via SSH?
for instructions refer the [link](https://github.com/droidian/droidian/wiki/Some-useful-tips-and-scripts#how-to-connect-via-ssh)

### How to change password/PIN?
Be sure to only use numbers in your password , otherwise you will be locked out at the lock screen (numeric only keyboard there).
 
``` sudo passwd droidian```

will let you have a custom password/PIN of any length.The limited is due to the fact that Phosh lockscreen currently only supports numbers,
once the limitation is fixed in future,you will not need be restricted to numeric password