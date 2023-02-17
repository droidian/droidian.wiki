Here is a list of information provided by the community to ease the usage of Droidian for the end user

# The devices (13-02-2023)

Currently supported devices 
* F(x)tec Pro¹ (qx1000)
* F(x)tec Pro¹-X (qx1050)
* Sony Xperia 5 (bahamut)

Devices popular here with working community ports:
* Google Pixel 3a/3a XL (sargo/bonito)	[install guide](https://github.com/droidian-sargo/device-page)
* Moto G Power (sofia)	[install guide](https://github.com/arpio23/droidian-images)
* Poco M2 Pro / Xiaomi Redmi Note 9 Pro / Pro Max / 9S (miatoll) [install guide](https://github.com/miatoll-linux/droidian)
* Xiaomi Redmi Note 7 Pro (violet) [install guide](https://devices.droidian.org/devices/violet)
* Xiaomi MIX 3 (perseus) [install guide](https://devices.droidian.org/devices/perseus)
* Xiaomi Redmi 9A (dandelion) [install guide](https://github.com/droidian-mt6765/device-page)
* Xiaomi Redmi 9C (angelica) [install guide](https://github.com/droidian-mt6765/device-page)
* Xiaomi Poco X3 (karna) [install guide](https://devices.droidian.org/devices/karna)
* Xiaomi Poco X3 NFC (surya) [install guide](https://devices.droidian.org/devices/surya)
* Xiaomi Redmi 7 (onclite) [install guide](https://github.com/droidian-onclite/device-page)
* Xiaomi Redmi Note 7 (lavender) [install guide](https://github.com/droidian-lavender/device-page)
* Samsung Galaxy S9 (starlte) [install guide](https://devices.droidian.org/devices/starlte)
* Samsung Galaxy S9+ (star2lte) [install guide](https://devices.droidian.org/devices/star2lte)
* Samsung Galaxy Note 9 (crownlte) [install guide](https://devices.droidian.org/devices/crownlte)

These devices have had past support for Droidian, but may no longer have active maintenance and could be running outdated versions with broken packages. Installing on these devices may result in numerous issues and roadblocks. If you are interested in maintaining the device or contributing to its progress, please reach out to the [Droidian Telegram](https://t.me/DroidianLinux) group or submit a merge request.
* Asus Zenfone Max Pro M2 (X01BD)
* OnePlus 6/6T (enchilada/fajita)
* Oneplus 3/3T (oneplus3)
* Pocophone F1 (beryllium)
* Xiaomi 6X (wayne)
* Xiaomi Mi A2 (jasmine)
* Xiaomi Mi 9T (davinci)
* Volla Phone (volla-yggdrasil)

## Unlocked phone.
To use an other OS/ROM than the default OS of the smartphone, the smartphone must be unlocked. Be aware, in some case the warranty will be loosed.

### OnePlus.
Enable OEM unlock and USB debugging
Boot to fastboot
`fastboot oem unlock`

### Sony.
https://developer.sony.com/develop/open-devices/get-started/unlock-bootloader#unlock-code

### Xiaomi.
It is not an easy operation. It is necessary to have :  
* an account in the Xiaomi's website;
* a SIM card with the ability to use Internet;
* a Windows to use the Xiaomi's tools associated with the navigator and the connection with the account on the Xiaomi's website. 
 
### Samsung.

For modern Samsung phones

Usuaully the following method :-
* Settings -> About phone -> click a couple of time on build number to enable Developer options (Enter pattern/password if prompted to)
* Settings -> Developer options -> Enable OEM unlocking
* Power off the phone
* Connect USB into PC and Phone
* Hold Volume Up + Volume Down
* A blue screen should appear with few options
* (WARNING, This will ERASE all your data), Long press on Volume Up should take you to unlock mode

For older phones (which droidian will *probably* not work with anyways but you can try if you have halium or stuff)
* Just do a quick search on "How to unlock bootloader of (Device Name/CODENAME)"

# Installation tips (04-23-2022)
## Resize 'rootfs.img'
To resize rootfs boot TWRP and type following commands:  
`# e2fsck -f /data/rootfs.img`  
`# resize2fs /data/rootfs.img 16G`  

## Hotspot network
Hotspot networks don't have access to mobile data as no routing is done. to fix this iptables can be configured to route the data.
Run these commands line by line

`sudo sysctl net.ipv4.ip_forward=1`

`sudo iptables -t nat -A POSTROUTING -o rmnet_data0 -j MASQUERADE`

`sudo iptables -A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`

`sudo iptables -A FORWARD -i wlan0 -o rmnet_data0 -j ACCEPT`

Check the interface 'rmnet_data'. it might be 0 or 1 or another number.

A warning was given about a possible problem for TWRP to backup a big 'rootfs' image.

## Choose the slot '0' or '1' - Eugenio 06-18-2022
you can always access android's bootctl on Droidian side so that you can switch slots (something like sudo android_bootctl set-current-slot 0/1)
on Android you probably need root to switch those

# Configuration tips (11-07-2022)
## The Mobian Wiki.
Don't forget that Droidian come from Mobian, that come from Debian. So the same tools are used to manage the packages, the Debian's documentation is usable.  
Dedicated to Mobian, there is the Wiki, mainly for some customizations : [Tweaks & Customizations](https://wiki.mobian.org/doku.php?id=tweaks)

## How to change the scale.
You can read the Mobian's Wiki : [Display related tweaks](https://wiki.mobian.org/doku.php?id=tweaks#display-related-tweaks). 

For all screen, create /etc/phosh/phoc.ini or edit a file that contains : 

> [output:HWCOMPOSER-1]  
> scale = 2 

You can set 'scale' at the value that you prefer.

## The Phosh's configuration.
You can look at : `/usr/share/phosh/phoc.ini`

# Compilation.

## Default toolchain from Eugenio (06-12-2022)
`Note that the default toolchain used is the android 9 one, you're supposed to change that (in kernel-info.mk) to match your kernel

Droidian ships

* gcc 4.9 (legacy kernels)
* clang-android-6.0-4691093 (recommended toolchain for android9)
* clang-android-9.0-r353983c (recommended toolchain for android10)
* clang-android-10.0-r370808 (recommended toolchain for android11)
another thing to note is that the android11 toolchain is only available on bookworm
Forwarded message from
Eugenio

    off the top of my mind:

    1) if you have CONFIG_BINDERFS, disable it, as droidian doesn't create the binder devices at the moment (it will in future)
    Just use CONFIG_ANDROID_BINDER_DEVICES as usual

    2) Ensure you have CONFIG_OVERLAY_FS=y

    4) if your boot image is version 3 or up you can't use the instructions in the Droidian porting guide as it doesn't support building those at the moment

## Links on the compilation (2022-07-10 From Jesus).

[xda-developers.com - REFERENCE: How to compile an Android kernel](https://forum.xda-developers.com/t/reference-how-to-compile-an-android-kernel.3627297/)  
[geeksforgeeks.org - Compile our own Android Kernel in 5 Simple Steps](https://www.geeksforgeeks.org/compile-our-own-android-kernel-in-5-simple-steps/)  
[xda-developers.com - REFERNCE How to compile an Android kernel.3627297](https://forum.xda-developers.com/t/reference-how-to-compile-an-android-kernel.3627297/)  
[xda-developers.com - Guide/Noobs Familiar - How To Build Android Kernel With Features!](https://forum.xda-developers.com/t/guide-noobs-familiar-how-to-build-android-kernel-with-features.3654336/)  
[xda-developers.com - Guide/Working with Android Kernel from Scratch](https://forum.xda-developers.com/t/guide-working-with-android-kernel-from-scratch.3909887/)  
[appuals.com - How to Update your Android Kernel to Latest Linux Stable](https://appuals.com/how-to-update-your-android-kernel-to-latest-linux-stable/)  
[Terminal_Heat_Sink - Compile a custom android kernel for Asus ROG Phone 2 using clang 10](https://youtu.be/b8-eOfWviU0)  
[Android & Linux Development - How to upstream the android kernel](https://youtu.be/ZDqJvOj3-aE)  

https://baalajimaestro.me/posts/2020/07/kernel-for-newbies/  
[Baalajimaestro - Kernel for newbies](https://baalajimaestro.me/posts/kernel-for-newbies/)

[Linuxhint - Linux kernel Development](https://youtu.be/598Xe7OsPuU)  
[Ashish Johnson -How to compile any Android stock kernel](https://youtu.be/cueEGjQES9o)  
[Cyberknight777 - How to Rebase a Kernel](https://cyberknight777.dev/posts/2021/09/how-to-rebase-a-kernel/)  
[Proton CLANG - This is a LLVM and Clang compiler toolchain built for kernel development.](https://github.com/kdrag0n/proton-clang) From Proxer05

## Good practices
On Droidian it is recommended to create a kernel package as the porting-guide says.

## GSI
GSI images (as in the Android sense) must work otherwise your device wouldn't get google's certification, The Halium image Droidian ships is in fact a stripped-down Android GSI, that's why you don't have to build that manually

# Tricks.
## Backup an encrypted partition (Eugenio / 2022-07-11).
`ssh root@192.168.2.15 "dd if=/dev/mapper/droidian_encrypted | gzip -c" | dd of=bk.img.gz status=progress`