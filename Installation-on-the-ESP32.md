This is a very compacted installation guide. Details will be added later on.

# Developement environment
The IDE of choice is Visual Studio Code (aka VSC) with the Platform.IO plugin.
Download and install VSC from https://code.visualstudio.com/download
When you have it running, open the Extention Manager and search for the PlatformIO IDE extention
Install the extention. After it's done its thing you'll need to restart VSC

# Get the project
Go to https://github.com/bdring/Grbl_Esp32 and either do a clone of the project to your local disk or download it in ZIP format and unpack.
As an alternative you can install the GitHub extnetion and do a clone vithin VSC.

# Open the project
In VSC go the the PlatformIO home page and click on Open Project. Go to the folder where you placed the project and open it. VSC will index all the code and get everything ready.

# Compile and download
In the toolbar at the bottom left click on the PlatformIO Build button. After a little while you should get a SUCCESS message. In case you do get errors, check them out carefully and fix them.
Now you are ready to connect the ESP32 WROVER to the compoter. Make sure you use a good quality cable. A cheapo charging cable will not work. Wait for a couple of seconds to get the computer to detect the device. Now click on the PlatformIO Upload botton in the toolbar at the bottom left. After a little while you'll see a SUCCESS message. In case you do get errors, read them carefully and fiw them.
Once the download is done, you'll see a WiFi access point call grbl_esp appear in the WiFi connector of your computer/phone.

# Connect to the ESP32
Connect your computer to the grbl_esp WiFi AP and browse to http://192.168.0.1. You'll be greeted with a pretty clean page saying it can't find the index.html file. Click on the Browse File button and go to the grbl_esp/data folder in your project. You'll see an index.html.gz file. Select it and them click on the upload button. Once the upload is done click on the ESP32 Interface button. You'll now be greeted by a full prompter face. This prompter face is controlling a virtual CNC machine, so all the functionalities are available.
See also https://github.com/bdring/Grbl_Esp32/wiki/ESP3D-Web-UI-for-Grbl_ESP32

# Connect to your home WiFi
If the ESP can't connect to your WiFi it will fall back to creating its AP. So it's always available through WiFi. Connect to the web site on the ESP like described above.
At the top left click on the ESP3D menu item. You'll get the form where you can set the SSID, pasword and IP address - if needed - of your home network. Every time you changed a field, click on the Set button next to the field. There is no Save button for the complete form.
Once your network settings are changed, clikc on the red button at the top and reset the ESP32. If you open up the Terminal you can now see the ESP search for the WiFi network and connect to it.
You can now connect to the ESP32 using the address http://grblesp.local/
