### This page is outdated. Please refer to https://github.com/GloDroid/glodroid_manifest/blob/master/README.md

#### Contents
- [Hardware](#Hardware)
  - [Required hardware](#Required-hardware)
  - [Supported boards](#Supported-boards)
  - [Additional equipment](#Additional-equipment)
- [Starting your GloDroid](#Starting-your-GloDroid)
  - [Setting up build environment](#Setting-up-build-environment)
  - [Getting GloDroid sources](#Getting-GloDroid-sources)
  - [Building bootable image](#Building-bootable-image)
  - [Deployment](#Deployment)
- [Additional options](#Additional-options)
  - [Android TV](#Android-TV)
- [Next steps](#Next-steps)
---

# Hardware

## Required hardware

- Orange Pi board (`Plus 2E` preferably);
- Power adapter 5V 3-4A;
- USB-to-TTL convertor and wires to connect it;
- micro-USB cable;
- Display and HDMI cable for connection;
- SD card (2 GB minimum);

## Supported boards

First of all, currently this project only supports `Orange Pi Plus 2E`,
so if you don't want to put extra effort into adding support for another board
then please choose Pi Plus 2E.

Porting other Orange Pi models is a doable thing,
though providing such support isn't covered by this instruction.

## Additional equipment

We strongly advice you to mount some cooling system like heatsink or fan onto your Orange Pi
since Android requires relatively much of resources to run
therefore overheats without fans or heatsinks will occur.  
Cooling is **necessary** for stable and long-term work of Android on Orange Pi.

Another piece of equipment necessary for work is obviously, 5V power adapter.
We suggest to use the one with 3-4A, since Android is a bit of resource-intensive OS.

Please note that Android **requires** display for work.
It simply won't lauch without it.  
Orange Pi has an HDMI connector to connect display, so please use it.  
There are no specific requirements for display though,
so you could use both typical desktop monitor or some chinese TFT car monitor.

Next, you need USB-to-TTL converter to connect to Orange serial port.  
It is needed for work with bootloader and kernel consoles via e.g. `minicom`.  
Each Orange Pi board has TTL UART (though it's location could vary).  
The interface uses 3 lines: Tx, Rx and GND.  
Converter connects to Orange by the following principle: Rx to Tx, Tx to Rx and GND to GND.  
Exact position of each pin could vary between Orange models, so please consult with documentation.

For example, here's how Orange Pi Win is connected:  
![UART connection to Orange](https://i.imgur.com/04QH2uE.png)
![UART connection to converter](https://i.imgur.com/BtyhB8X.png)  
_(White wire is GND, purple one connects Rx to Tx, grey one connects Tx to Rx.)_

---

# Starting your GloDroid

## Setting up build environment

This tutorial assumes using of Ubuntu LTS 14.04 and above.
(You could refer for details to Refer to the [instruction from Google](https://source.android.com/setup/build/initializing).)

You should have installed development packages:
- [AOSP requirements](https://source.android.com/setup/build/initializing#installing-required-packages-ubuntu-1404).
- Additional packages:
```bash
sudo apt-get install swig repo python-dev python3-dev libssl-dev flex bison
pip install Mako
```

## Getting GloDroid sources
```bash
mkdir -p GloDroid
cd GloDroid
repo init -u https://github.com/GloDroid/glodroid_manifest
repo sync --current-branch --quiet
```

## Building bootable image

Orange Pi launches OS from SD-card, therefore you should build image and write it to the one.  
SD-card with 2 GB storage would be enough, since now Android image takes like 1,2 GB.

To build Android execute the following commands from Android directory:
```bash
source ./build/envsetup.sh
lunch plus2e-userdebug
make sdcard
```

## Deployment

After building Android you could find `out/target/product/sdcard.img` file.  
Use it to flash SD-card with _dd_ or some better tool, for example:
```bash
export card=/dev/sdX
dd if=out/target/product/plus2e/sdcard.img of=${card} bs=4k count=300000
sync
```

- Put SD-card in corresponding port.
- Connect Orange Pi to power source.
- Attach your development machine to the Orange via usb for use of adb later.
- Execute `minicom -D /dev/ttyUSB0` to see bootloader logs from board.
- Turn your board on.
- Enjoy launch of Android (or failure to do so).

---

# Additional options

You could also build an alternative Android flavours.  
At the moment you can only build Android TV.

## Android TV

Android TV is a version of the Android operation system for television and multimedia systems.
Android TV includes some applications that are only required for Android TV.

To build Android TV, you need to set the `DEVICE_TYPE` variable to `tv`
***before*** invoking the `make` command:
```bash
export DEVICE_TYPE=tv
make sdcard
```

---

# Next steps

Things to do after getting Android launched:
- Build and run [[VTS]] tests.
- Check the [[Roadmap]] on features to work on.
- Check the [issues](https://github.com/GloDroid/glodroid_manifest/issues) and try to resolve them.
- Submit any newly found issues.
