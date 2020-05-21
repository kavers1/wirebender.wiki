By default the GRBL_ESP code will create a WiFi access point called grbl_esp. The passowrd for this access point is 12345678. This setting can be found in the wificonfig.h file. If you want your ESP to connect to your own network, you can do this in different ways

* Install the Web_UI interface, connect to the website on the ESP and change the WiFi setting there
* Use a terminal and enter the following commands. The terminal of Visual Studio Code does not support sending text (yet). The easiest solution is to use the Terminal Monitor from the Arduino IDE at a baud rate of 115200.
  * [ESP100]YourSSID
  * [ESP101]YourPassword
  * [ESP110]STA

Source : https://github.com/bdring/Grbl_Esp32/wiki/Setting-up-the-Wifi-Network
