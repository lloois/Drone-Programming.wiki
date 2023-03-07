# Installation
The installation instruction is mostly simular to this guide form [RC Bellergy](https://bellergy.com/6-install-and-setup-mavlink-router/)
Some minor fixes and adjustmends had to be done so it is needed to follow this guide to make it working.

### Change swap sice
To install mavlink, there is usualy a need to incease the swapsice of the raspberry pi.
To increase the swapsice on the sd card, follow this steps:

* `sudo dphys-swapfile swapoff`

open the swapfile:

* `sudo nano /etc/dphys-swapfile`

increase the sice, 1024 should be enough. Change the value `CONF_SWAPSIZE=1024`

inicialise the swapfile
* `sudo dphys-swapfile setup`

activate swap again:
* `sudo dphys-swapfile swapon`

### install mavlink
type the  following comands:

* `sudo apt update`
* `sudo apt install git`

* `git clone https://github.com/intel/mavlink-router.git`
* `cd mavlink-router`
* `git submodule update --init --recursive`
* `sudo apt install git meson ninja-build pkg-config gcc g++ systemd`

* `sudo pip3 install meson`
* `meson setup build .`
* `ninja -C build`
`* sudo ninja -C build install`

* `sudo mkdir /etc/mavlink-router`
* `cd /etc/mavlink-router`
* `sudo pico main.conf`

change config like this:

 * [General]
*    TcpServerPort=5760
*    ReportStats=false
*    MavlinkDialect=common

* [UartEndpoint serial0]
*    Device=/dev/ttyAMA0
*    Baud=38400

* [UdpEndpoint local]
*    Mode=normal
*    Address=127.0.0.1
*    Port=14550