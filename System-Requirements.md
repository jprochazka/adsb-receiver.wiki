### Operating System

The project files should work on most any current Debian Jessie derived Linux distribution. The following is a list of such distribution on which the installation process has been tested by myself personally. There has been report from the community of success with other lesser known "device specific" distributions as well.

* Debian 8.x Jessie _(recommended for desktop/laptop PC use)_
* Raspbian Jessie _(recommended for Raspberry Pi use)_
* Ubuntu 16.04 Xenial Xerus
* Ubuntu 14.04 Trusty Tahr
* Linux Mint 18
* Linux Mint 17

### Hardware

Any somewhat up to date desktop/laptop PC or Raspberry Pi should be capable of running the base installation options outlined below. However keep in mind depending on the feeder options you select your device's CPU load and memory usage will increase which may result in the need for more powerful hardware.

**Base dump1090-mutability/dump1090-fa and the web portal w/ lite options.**

* A device such as a desktop/laptop PC or Raspberry Pi.
* An RTL-SDR dongle containing a R820T or R820T2 tuner.
* An antenna tuned to receive the 1090MHz frequency.

**The above with dump978 setup as well.**

* An additional RTL-SDR dongle containing a R820T or R820T2 tuner.
* An additional antenna tuned to receive the 978MHz frequency.

**Any of the above with the web portal w/ advanced options.**

* A durable data storage medium such as an internal or external hard drive.

_It is highly recommended you **DO NOT ENABLE ADVANCED FEATURES ON DEVICES USING A SD CARD** as the devices data storage medium. Doing so will shorten the life expectancy of the SD card greatly._