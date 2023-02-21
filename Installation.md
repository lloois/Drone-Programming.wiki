Here I want to describe the installation of APSync in the Raspberry Pi Zero 2 and the setup in order to start Programming

### Setup the Raspberry Pi
First we need an image on the Raspberry. We can install an complete image on an SD Card from [here](https://www.docs.rpanion.com/software/rpanion-server). Follow the instructions and flash it with the Software balenaEtcher. 
Next we want to add a file named `wpa_supplicant.conf` to the boot folder on the SD card to get into whe WiFi. 
next we want to add the following lines of code into the File:

        `country=DE (add your Countrycode here)`
        `update_config=1`
        `ctrl_interface=/var/run/wpa_supplicant`
        
        `network={`
            `scan_ssid=1`
            `ssid="my_wifi_name_here"`
            `psk="my_wifi_password_here"`
        `}`

Then we can insert the sd card in the Raspberry Py and can set up an SSH connection to our raspberry. 
The username will be `pi` and the password will be `raspberry`
