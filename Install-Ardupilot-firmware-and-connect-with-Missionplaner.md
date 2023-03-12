The Ardupilot project includes any subprojects. For this example the GUI of Ardupilot, [Missionplaner](https://ardupilot.org/planner/docs/mission-planner-overview.html) is used for Windows.

It is necessary to the flightcontroller to the Pc with USB. A device should be listed in the Devicemanager.
When listing the details, you can check the Baudrate, which should be the same in Missionplaner in Order to connect with the device. 
![image](https://user-images.githubusercontent.com/74785007/220932739-a30eb54d-878e-4476-ba83-e1e8a9fa3127.png)

If Windows has any problems detecting the flightcontroller, using custom drivers by the tool [Zadig](https://zadig.akeo.ie/) can help.

* At first connect the USB cable while pressing the bootloader-button on the flightcontroller. 
* Then select the correct firmware for your flightcontroller [here](https://firmware.ardupilot.org/Tools/Bootloaders/)
* Flash the image to your flightcontroller with balenaEtcher or Betaflightconfigurator
* reconnect via USB
* Open Missionplaner, select the correct baudrate and click connect
* The connection is set, when Missionplaner says connected