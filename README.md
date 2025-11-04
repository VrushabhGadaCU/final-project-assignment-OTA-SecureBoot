# Steps to Create a Custom Raspberry Pi Image Using Yocto

## Prerequisites

### Step 1: Install Dependencies
```
sudo apt-get install build-essential chrpath cpio debianutils diffstat file gawk gcc git iputils-ping libacl1 liblz4-tool locales python3 python3-git python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo unzip wget xz-utils zstd
```

## Setup

### Step 2: Clone Poky (Yocto Project Reference Distribution)
```
git clone --depth 1 git://git.yoctoproject.org/poky poky
```

### Step 3: Clone meta-raspberrypi Layer
```
git clone --depth 1 https://github.com/agherzan/meta-raspberrypi.git
```

### Step 4: Initialize the Build Environment
```
cd poky
source oe-init-build-env ../build
```

## Configuration

### Step 5: Configure the Target Machine

Edit `build/conf/local.conf` and set the target machine:
```
MACHINE ?= "raspberrypi4-64"
```

### Step 6: Optimize Build Performance (Optional)

Add the following to `build/conf/local.conf` to utilize your host machine's full computational power. Adjust the numbers based on your CPU cores:
```
BB_NUMBER_THREADS ?= "8"
PARALLEL_MAKE ?= "-j 8"
```

### Step 7: Enable SSH and systemd

Add the following to `build/conf/local.conf`:
```
# Add openssh-server to the image
IMAGE_INSTALL:append = " openssh"

# Use systemd (optional)
DISTRO_FEATURES:append = " systemd usrmerge"
VIRTUAL-RUNTIME_init_manager = "systemd"
```

### Step 8: Configure Layers

Edit `build/conf/bblayers.conf` to include the meta-raspberrypi layer. Update the paths according to your directory structure:
```
# POKY_BBLAYERS_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
POKY_BBLAYERS_CONF_VERSION = "2"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
  /home/vrushabh/Documents/CuBoulder/AESD/Project/poky/meta \
  /home/vrushabh/Documents/CuBoulder/AESD/Project/poky/meta-poky \
  /home/vrushabh/Documents/CuBoulder/AESD/Project/poky/meta-yocto-bsp \
  /home/vrushabh/Documents/CuBoulder/AESD/Project/meta-raspberrypi \
  "
```

**Note:** Replace `/home/vrushabh/Documents/CuBoulder/AESD/Project/` with your actual project path.

## Build

### Step 9: Build the Image
```
cd poky
source oe-init-build-env ../build
bitbake core-image-minimal
```

**Note:** The first build may take several hours depending on your hardware and internet connection.

### Step 10: Locate the Built Image

After a successful build, the image will be located at:
```
build/tmp/deploy/images/raspberrypi4-64/
```

Look for files like `core-image-minimal-raspberrypi4-64.wic.bz2` or similar.

## Flashing the Image

Use a tool like `dd`, `balenaEtcher`, or `Raspberry Pi Imager` to flash the image to an SD card.

use **lsblk** to find the /dev/sdX value

Example using `dd`:
```
bunzip2 core-image-minimal-raspberrypi4-64.wic.bz2
sudo dd if=core-image-minimal-raspberrypi4-64.wic of=/dev/sdX bs=4M status=progress
sync
```

**Warning:** Replace `/dev/sdX` with your actual SD card device. Double-check to avoid data loss!

## References

- [Yocto Project Quick Start Guide](https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html)
- [meta-raspberrypi Documentation](https://github.com/agherzan/meta-raspberrypi)
- [Yocto Project Documentation](https://docs.yoctoproject.org/)