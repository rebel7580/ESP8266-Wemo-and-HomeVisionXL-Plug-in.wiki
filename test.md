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
This tab contains a list of supported external devices.
* ''Device Name'' is the name of the device for use by serial and NetIO commands. It must be unique among both external and X-10 device names. It can be the same as the topic (but cannot contain "<", ">", "/" or spaces).
* ''Topic'' is the topic used for publishing and subscribing. See below for Topic rules.
* The ''Flag/Var'' column shows the Flag (f#) or Variable (v#) assigned to the device. If none is assigned, a "-" will show.
* The ''Macro'' column shows the Macro(s) assigned to the device in the form {on macro}#/{off macro}#. If no macro is assigned, a "-" will show.
* The ''State'' column will show "On" or "Off", depending on the reported state of the device. If the payload was an number, its value, truncated to an integer and masked by 0xFF, will be displayed. If a variable is assigned, then this is the value that will be written to the variable. When the state has not (yet) been reported, a "-" will show.
* For each device, its row will be displayed in RED text if the device is reported as "off line" by an LWT message. However, if an "on Line" LWT or a POWER state messages is received, the row will display in BLACK text.
* Rows can be sorted in ascending or descending order by ''Device Name'' or ''Topic'' by clicking on the column header.

''New/Edit/Delete External Devices''

* To enter a new device, click the "New" button, and start with the ''Topic''.
** A "Standard" topic, for which substitution is performed, is indicated by enclosing it in "<" and ">". E.g., "<{topic}>". When such a device is commanded to turn on, it will be "published" by:  
     cmnd/{topic}/POWER  ON
** Topics can contain multiple levels, indicated by "/", but should not start or end with a "/".
** Standard topics should not contain a "#" wildcard, since it must be the last character in a full topic, which isn't possible if substitution is done. The "#" wildcard is allowed if the topic does not end with a ">".
** Standard and custom topics can contain "+" wildcards, once per level. Examples:
**; "+"
**: - Matches all topics!
**; "+/a"
**: - Matches all two level topics with "a" as the second level.
**; "a/+"
**: - Matches all two level topics with "a" as the first level.
**; "+/a/+"
**: - Matches all three level topics with "a" as the middle level.
** ''Device Names'', not topics, are used by NetIO and serial commands to publish commands to MQTT devices. If the "topic" is simple and descriptive, it can be copied to the ''Name'' field. If the "topic" is multi-level, ''Name'' must be simpler.
** There is some validation of the ''Topic'' and ''Device Name'' fields to enforce the above rules and to avoid duplication, but it may not be perfect.
** For each device, an HV Flag or Variable can be assigned. Assigning a Flag or Variable is optional. There is no checking to make sure a Flag or Variable is not used more than once.
** Macros can be assigned for "On" and "Off" states.
* Devices can be edited by clicking the "Edit" button. This brings up the same window used for adding a new device.
* Use the "Delete" button to delete a device. When a device is deleted, the Plug-in un-subscribes to any topics related to that device.
* When "Done" is clicked, devices with standard topics are subscribed to their state and LWT full topics. Devices with custom topics are subscribed only to the topic as-is.