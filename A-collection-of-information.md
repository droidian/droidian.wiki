Below, I (LK555) make a collection of information from the Matrix channel. I'm not a developer, I only try to work like an archivist that record the information that seems frequently given. So, if all developers write that 'The pigs can fly', you probably find here this sentence ;-)

# The devices (04-23-2022)

Currently supported devices 
* F(x)tec Pro1
* Sony Xperia 5 (still experimental - 05-06-2022)

Unmantained devices that might be dropped at least from stable releases soon:  
* Google Pixel 3a
* Volla Phone

Devices popular here with working community ports:  
* OnePlus 6/6T
* Pocophone F1, code name 'Beryllium'.
* Xiaomi miatoll family (Redmi Note 9 Pro, Redmi Note 9s, Redmi Note 9 Pro Max, POCO M2)
* Xiaomi Mi A2, Mi 6X

## Unlocked phone.
To use an other OS/ROM than the default OS of the smartphone, the smartphone must be unlocked. Be aware, in some case the warranty will be loosed.

### Sony.
https://developer.sony.com/develop/open-devices/get-started/unlock-bootloader#unlock-code

### Xiaomi.
It is not an easy operation. It is necessary to have :  
* an account in the Xiaomi's website;
* a SIM card with the ability to use Internet;
* a Windows to use the Xiaomi's tools associated with the navigator and the connection with the account on the Xiaomi's website. 
 

# Installation tips (04-23-2022)
## Resize 'rootfs.img'
To resize rootfs boot TWRP and type following commands:  
`# e2fsck -f /data/rootfs.img`  
`# resize2fs /data/rootfs.img 16G`  

A warning was given about a possible problem for TWRP to backup a big 'rootfs' image.

# Configuration tips (04-25-2022)
## The Mobian Wiki.
Don't forget that Droidian come from Mobian, that come from Debian. So the same tools are used to manage the packages, the Debian's documentation is usable.  
Dedicated to Mobian, there is the Wiki, mainly for some customizations : [Tweaks & Customizations](https://wiki.mobian.org/doku.php?id=tweaks)

## How to change the scale.
You can read the Mobian's Wiki : [Display related tweaks](https://wiki.mobian.org/doku.php?id=tweaks#display-related-tweaks). 

For all screen, create /etc/phosh/phoc.ini or edit a file that contains : 

> [output:HWCOMPOSER-1]  
> scale = 2 


You can set 'scale' at the value that you prefer.