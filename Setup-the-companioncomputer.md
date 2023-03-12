Here I want to describe the installation of APSync in the Raspberry Pi Zero 2 and the setup in order to start Programming

### Set up the Raspberry Pi with Rpanion
A easy way is to install the OS and Rpanion is to flash an image on the Raspberry. An complete image for the SD Card is [here](https://www.docs.rpanion.com/software/rpanion-server). Follow the instructions and flash it with the Software [baleneEtcher](https://www.balena.io/etcher#download-etcher). 
Next add a file named `wpa_supplicant.conf` to the boot folder on the SD card to get into the WiFi. 
Then add the following lines of code into the File:

        `country=DE (add your Countrycode here)`
        `update_config=1`
        `ctrl_interface=/var/run/wpa_supplicant`
        
        `network={`
            `scan_ssid=1`
            `ssid="my_wifi_name_here"`
            `psk="my_wifi_password_here"`
        `}`

Of curse, the country code, ssid and psk has to be modified.

Then we can insert the SD card in the Raspberry Pi and can set up an SSH connection to our raspberry. 
The username will be `pi` and the password will be `raspberry`

### Installations on the Raspberry Pi
Type in the following orders to install everything that is needed

* `sudo apt-get update`
* `sudo apt-get upgrade`
* `sudo apt-get install python3-pip`
* `sudo apt-get install python-dev`
* `sudo pip install future`
* `sudo apt-get install screen`
* `sudo apt-get install python3-lxml`
* `sudo apt-get install python3-wxgtk4.0`
* `sudo pip install pyserial`
* `sudo pip install dronekit`
* `sudo pip install MAVProxy`

### Activate UART
To go to the raspi-config, type `sudo raspi-config`
then go to `interface options`, select I6 `Serial Port`
* Would you like a login shell to be accessible over serial? `No`
* Would you like the serial port hardware to be enabled? `Yes`

### Disable Bluetoothdevice that is using UART
* check for it with `ls /dev/ttyAMA0`
* then edit the config.txt file `sudo nano /boot/config.txt`
* add the following line after `[all]`:
`dtoverlay=pi3-miniuart-bt` and `enable_uart=1`
* reboot `sudo reboot`

### Check for the connection with the Flightcontroller
`mavproxy.py --master=/dev/ttyAMA0`

If it fails, check for the baudrate. 57600 is a typical value, which can be changed in Missionplaner.

From here on, you can continue giving commands by [MAVProxy](https://ardupilot.org/mavproxy/)
