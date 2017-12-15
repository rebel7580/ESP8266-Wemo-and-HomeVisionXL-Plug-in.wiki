# Overview
This project provides code to control ESP8266 Wemo emulating devices via HomeVision. The ESP8266 device is also natively supported by Alexa (i.e., no extra Alexa skill is required to control it.)

<b>You must have a HomeVision Controller running HomeVisionXL software with the Wemo plug-in and ESP8266 based devices for this to work.</b>

The ESP8266 part of this project is based on the work of Nassir Malik. See his Youtube tutorials at https://www.youtube.com/channel/UCn8v7OzXk7IqRdKZdf14yjA and code at https://github.com/nassir-malik

The HomeVisionXL plug-in is based in part on the work of Schelte Bron.

<b> This is a work-in-progress and is subject to change.</b>

In this project you will be able to control an ESP8266 device as a Belkin Wemo.
Edit the [ESP8266-Wemo-Sonoff-and-HomeVisionXL-Plug-in.ino](https://github.com/rebel7580/ESP8266-Wemo-and-HomeVisionXL-Plug-in/blob/master/ESP8266_Wemo_Sonoff_and_HomeVisionXL/ESP8266_Wemo_Sonoff_and_HomeVisionXL.ino) code to include your WiFi SSID and passcode and a unique device name. This name will be used with Alexa.

You may also need to change relay and port pins for your particular hardware.

Set up your ESP8266 for downloading and download the modified code to it.
If you aren't sure how to program the ESP8266 devices, see Nassir Malik's excellent tutorials.

Note: The software at [Sonoff-Tasmota](https://github.com/arendst/Sonoff-Tasmota) is significantly more powerful and is recommended as the code to flash into Sonoff devices.
## Alexa Control
You should be able to discover the device with Alexa. It will appear as a "WeMo Switch".
(It may also work with Google Home, but I haven't tested with one.)

## HTTP Requests
Commands can be sent directly to devices via HTTP GETs.
The HTTP request is like this:
<pre>
      http://{device IP addr}/cm?cmnd=xx
</pre>
Possible values for xx (case insensitive) are "power off" | "power on" | "power toggle" | "power".
The request must encode the space in some of the commands to %20, e.g., 
<pre>
      http://{device IP addr}/cm?cmnd=power%20on
</pre>

Response is "{device name} {On|Off}"

These commands can be sent by any thing that can generate HTTP commands: the wemo.hap plug-in (see below), a home automation system (e.g., ha-bridge), or simply a web browser.

## HomeVisionXL Wemo.hap Plug-in
HomeVision control of the devices is achieved via the [wemo.hap](https://github.com/rebel7580/ESP8266-Wemo-and-HomeVisionXL-Plug-in/blob/master/wemo.hap) HomeVisionXL plug-in.  The plug-in goes with the ESP8266 code "Wemo" emulator. However, the HTTP command structure matches the requirements of [Sonoff-Tasmota](https://github.com/arendst/Sonoff-Tasmota), so that Sonoff software can be used as well. 
### Plug-in Configuration
The plug-in's configuration screen (Plugins->Wemo) allows you to manually enter multiple device names and their corresponding IP addresses and ports or use <i>discovery</i> to find them on your network. You can use a combination of manual and discovery.
### Device list
The device list contains the devices you can control.
Each device needs a name, IP address and port.
Device names are how you address the devices from within HomeVisionXL. Device names should be pronounceable (if you want to control it via Alexa) alpha-only strings without spaces.
They do NOT need to be the same as the device names in the ESP8266 software, however, it is probably unwise for them to differ. If using discovery, the device name in the device is retrieved and displayed in the list, in which case they will be the same.
1. You can add a new device via the "New" button.
1. You can edit a device via the "Edit" button after highlighting the device entry, or double-clicking the entry.
1. You can delete a device with the delete button after highlighting a device entry.
1. You can sort the list by clicking either the "Device Name" or "IP Addr" header. Clicking again will reverse the sort order.
1. You can execute an "On", "Off", "Toggle" or "State" command by right-clicking on a device entry, allowing you to validate proper connectivity to your device(s).

**Note**: While the plug-in allows you to set the port, the devices in this project use port 80.

### Device Discovery
**Note**: Device Discovery is not yet working on Windows based computers. It does work on Linux machines (e.g., a Raspberry PI.)

Device Discovery can be used to find all your Wemo emulated devices on your network without have to know what their IP address are.
Discovery is enabled via the "Allow Discovery" check box. Actual discovery is started by clicking the "Discover" button. It will take several seconds to find devices and populate the Device List. Once started, the discovery process will automatically refresh based on the "max-age" interval of the last device found. Assuming this would be a Wemo emulated device, that interval is 24 hours. You can disable refresh operation by unchecking the "Allow Discovery" box once the initial discovery is finished.

Notes on Discovery:
* If you made manual additions or changes to the device list, save them by exiting the Configuration screen, then reenter Configuration to run Discovery. Otherwise, your manual changes will be lost.
Although it is hard to imagine why you would do both manual and Discovery methods, you can do that.
* Since there can be only one device with a given name and IP address, a device found during discovery will replace any existing device(s) in the device list with the same IP address or name.

### Committing your changes
Changes made in the Configuration screen, including discovered devices, are not saved until you click "Done".

### Command Triggers
Commands can be sent to a device via a serial command or via the NetIO plug-in.
The keyword strings for NetIO and serial are set to convenient defaults but can be changed in the Configuration screen if desired.

Using the defaults, a HomeVision serial command would be:
<pre>
     wemo: [device] [0|off | 1|on | 2|toggle | state];
</pre>
You can test your proper serial command syntax by using the "Serial Test" window of HomeVisionXL.

The NetIO plug-in format would be:
<pre>
     sends: netioaction wemo [device] [0|off | 1|on | 2|toggle | state]
</pre>  
### HomeVision Schedule Example
Suppose you have two lights, one of which is an X-10 device, with address B15, and one is a Sonoff device, called "BackPorch", and you want to turn them both on for 10 minutes if an X-10 motion detector (with address B1) is triggered. You might have something like this for the "B1" ON action: 
<pre>
X-10: B 15 (Front Porch Lights) On
Serial port 1 (Main serial port): Transmit string 'wemo: BackPorch on;'
Wait 0:10:00:00 with timer #1 (Outside Lights Delay), Then:
   X-10: B 15 (Front Porch Lights) Off
   Serial port 1 (Main serial port): Transmit string 'wemo: BackPorch off;'
End Wait
</pre>
### HTTP commands to Devices
The plug-in converts the serial or NetIO trigger into the appropriate HTTP format and sends a HTTP GET request to the appropriate device. 

An HV Flag can be assigned to each device. It will be set/cleared according to the response back from the device.

The HTTP commands in the plug-in can be modified to do commands supported by other ESP8266 emulations.
Although the plug-in itself will need to be changed, the changes should be fairly easy of they follow the basic structure above.
