Some experimental features can be tested during development by adding package dedicated feature branches on the apt sources lists.
To accomplish this you'll need to add a new repository to your apt's [sources list](https://wiki.debian.org/SourcesList).

Here's some experimental branches that can be tested:

# Vibration and notification led

```
# echo "deb http://droidian-feedbackd.repo.droidian.org/bullseye-libhardware/ bullseye main" > /etc/apt/sources.list.d/feedbackd.list
# apt update
# apt install feedbackd
```

_*reported to break phosh startup on some devices such as yggdrasil_

# Power Management

```
# echo "deb http://droidian-stated.repo.droidian.org/bullseye-initial-implementation/ bullseye main" > /etc/apt/sources.list.d/stated.list
# apt update
# apt install stated
```

# Android apps support (Waydroid)

```
# echo "deb deb http://droidian-waydroid.repo.droidian.org/bullseye-initial-implementation/ bullseye main" > /etc/apt/sources.list.d/waydroid.list
# echo "deb http://droidian-pulseaudio-config-droid.repo.droidian.org/bullseye-waydroid/ bullseye main" >> /etc/apt/sources.list.d/waydroid.list
# apt update
# apt install waydroid pulseaudio-config-droid
```