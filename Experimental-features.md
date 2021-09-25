Some experimental features can be tested during development by adding their respective repository on the apt [sources list](https://wiki.debian.org/SourcesList).

Here's some experimental branches that can be tested:

# Power Management

```
# echo "deb http://droidian-stated.repo.droidian.org/bullseye-initial-implementation/ bullseye main" > /etc/apt/sources.list.d/stated.list
# apt update
# apt install stated
```

# Android apps support (Waydroid)

```
# echo "deb http://droidian-waydroid.repo.droidian.org/bullseye-waydroidtool/ bullseye main" > /etc/apt/sources.list.d/waydroid.list
# apt update
# apt install waydroid
```

# Accelerated flatpaks

```
# echo "deb http://droidian-libhybris.repo.droidian.org/bullseye-flatpak/ bullseye main" > /etc/apt/sources.list.d/flatpak-hybris.list
# echo "deb http://staging.repo.droidian.org/ bullseye main" >> /etc/apt/sources.list.d/flatpak-hybris.list
# apt update
# apt install flatpak-hybris flatpak-extension-gl-hybris flatpak-extension-gl-hybris-tls-padding
```