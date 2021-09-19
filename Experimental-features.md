Some experimental features can be tested during development by adding their respective repository on the apt [sources list](https://wiki.debian.org/SourcesList).

Here's some experimental branches that can be tested:

# Vibration and notification led

```
# echo "deb http://droidian-feedbackd.repo.droidian.org/bullseye-gbinder/ bullseye main" > /etc/apt/sources.list.d/feedbackd.list
# apt update
# apt install feedbackd
```

# Power Management

```
# echo "deb http://droidian-stated.repo.droidian.org/bullseye-initial-implementation/ bullseye main" > /etc/apt/sources.list.d/stated.list
# apt update
# apt install stated
```

# Android apps support (Waydroid)

```
# echo "deb deb http://droidian-waydroid.repo.droidian.org/bullseye-waydroidtool/ bullseye main" > /etc/apt/sources.list.d/waydroid.list
# apt update
# apt install waydroid
```