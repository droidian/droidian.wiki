# sxmo on droidian (wip)

since there are several people interested in having **sxmo** on **droidian** we should share all the information to solve this quest here:

we have to build the wlroots library with patches required to render through Android HAL for graphics.


first we install dependencies:
```
sudo apt-get install meson \
  ninja-build \
  gcc \
  cmake \
  expat \
  libexpat1-dev \
  libxml2-dev \
  build-essential \
  graphviz \
  doxygen \
  xsltproc \
  xmlto \
  libegl-dev \
  libgles-dev \
  libdrm-dev \
  libgbm-dev \
  libinput-dev \
  libxkbcommon-dev \
  libpixman-1-dev \
  libpng-dev \
  libavcodec-dev \
  libavformat-dev \
  android-headers-28 \
  libhybris-dev

```

we also need **wayland-server**:

```
git clone https://gitlab.freedesktop.org/wayland/wayland
```

build it and install (do we need a PREFIX? or buld without):

```
cd wayland
meson build/ --prefix=PREFIX
sudo ninja -C build/ install
```

then we clone the rebased wlroots:
```
git clone https://
github.com/arpio23/wlroots/tree/droidian
/bookworm
```

build it:
```
cd wlroots
meson build
ninja -C build
```

and install it:
```
sudo ninja -C build install
```

I am not sure if we should have added some patches somewhere?

then we build [sxmo](https://git.sr.ht/~stacyharper/sxmo-factory)

does this script work on debian?
```
git clone https://git.sr.ht/~stacyharper/sxmo-factory
```
make it executable and build:
```
cd sxmo-factory
sudo chmod +x build.sh
sxmo.sh --wayland
```

make some debian related changes (are they necessary?):
https://salsa.debian.org/DebianOnMobile-team/sxmo-utils/-/tree/debian/sid/debian/patches


add the device profile:
https://man.sr.ht/~anjan/sxmo-docs-next/SYSTEMGUIDE.md#writing-a-deviceprofile

workaround the notch:


