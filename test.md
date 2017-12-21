== Overview ==

The MQTT Client Plug-in provides an client interface to MQTT for HomeVision. The MQTT interface has two distinct areas:

* "External" non-X10 MQTT devices can be controlled and status can be received from them. Actions such as setting Flags or Variables and running macros can be taken based on that status. The plug-in PUBLISHES command topics to these devices and SUBSCRIBES to status topics from these devices.
* X-10 devices defined in HomeVision can be controlled by external entities via MQTT. The plug-in PUBLISHES status topics from these devices and SUBSCRIBES to command topics to these devices.

The client plug-in is designed to work easily with Tasmota based devices, using a similar basic topic and LWT structure. Other devices that follow different topic structures likely can be accommodated as well.

== Supported MQTT Topics ==

'''Standard and Custom Topics'''<br /><br /> Topics can be assigned to devices either as abbreviated ("Standard") topics or full topics. Standard topics follow the Tasmota structure, so only the unique sub-topic portion need be entered. Standard topics are indicated by enclosing the sub-topic with "<" and ">". If a topic starts with a "<", the appropriate prefix is automatically added. If a topic ends with a ">", the appropriate postfix is automatically added. <br /><br /> In fact, if a topic has only a "<" OR a ">", then only the appropriate prefix OR postfix is automatically added. Otherwise, the topic is used as-is without any additional portions prepended/appended to it. Thus by not putting "<" and ">" around your topic, you can use any topic structure you want. <br /><br />'''Standard Command Topics'''<br /><br /> The following command topics are supported:

 
         Full Topic     Payload
     cmnd/{topic}/POWER  ON
     cmnd/{topic}/POWER  OFF
     cmnd/{topic}/POWER  TOGGLE
     cmnd/{topic}/POWER  {empty} 

{topic} is defined during device configuration. <br /> The plug-in ''publishes'' commands to external devices. Usually, after receiving one of these commands, an external device will publish its state. The plug-in receives this report by subscribing to the state topic. (See next.) An empty payload requests the device to publish its state without changing the state of the device. <br /><br /> HomeVision X-10 devices ''subscribe'' to commands so that external entities can control them. Currently, only ON, OFF and TOGGLE are supported. <br /><br />'''Standard State Topic'''<br /><br /> For each external device, the plug-in ''subscribes'' to a state topic as follows:

 
         Full Topic     
     stat/{topic}/POWER

If received, the plug-in looks for a message of "on" or "off" and takes action according to the device's configuration. <br /><br /> When an X-10 device changes state, the plug-in will ''publish'' a state command to indicate the device's new state. <br /><br />'''Last Will and Testament Topic'''<br /><br /> For each external device ''with a standard topic'', the plug-in ''subscribes'' to a ''Last Will and Testament'' topic as follows:

 
         Full Topic     
     tele/{topic}/LWT

If received, the plug-in looks for a message of "online" or "offline". <br /><br /> LWT is not supported for X-10 devices.

== Configuring Devices ==

'''Ext Devices Tab'''