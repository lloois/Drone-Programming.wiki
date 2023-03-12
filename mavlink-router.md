# Installation
The installation instruction is mostly similar to this guide from [RC Bellergy](https://bellergy.com/6-install-and-setup-mavlink-router/)
Some minor fixes and adjustments had to be done, so it is needed to follow this guide to make it working.

### Change swap sice
To install mavlink, there is usually a need to increase the swapsice of the Raspberry Pi.
To increase the swapsice on the SD card, follow these steps:

* `sudo dphys-swapfile swapoff`

open the swapfile:

* `sudo nano /etc/dphys-swapfile`

Increase the size, 1024 should be enough. Change the value `CONF_SWAPSIZE=1024`

Initialize the swapfile
* `sudo dphys-swapfile setup`

activate swap again:
* `sudo dphys-swapfile swapon`

### install mavlink
type the  following commands:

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

### Start mavlink-router

`mavlink-routerd -e 192.168.178.35` (change the ip adress to your groundstation)

### Connect QGroundcontrol to mavlink-router

![image](https://user-images.githubusercontent.com/74785007/223428624-7e437010-10c2-407a-8ac5-b20687fa90c8.png)

### autostart with systemctl

make file
`sudo nano /etc/systemd/system/mavlink-router.service`

[Unit]
Description=MAVLink Router
Wants=zerotier-one.service
After=network-online.target zerotier-one.service

[Service]
Type=simple
ExecStart=/usr/bin/mavlink-routerd -e {groundstation}:14550
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target

start service 
`sudo systemctl start mavlink-router.service`

see errors
`sudo journalctl -u mavlink-router.service`

enable
`sudo systemctl enable mavlink-router.service`

check status
`systemctl status mavlink-router.service`