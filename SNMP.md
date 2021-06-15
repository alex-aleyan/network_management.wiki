## SNMP (Simple Network Management Protocol)

### Links:
- Tutorials:
    - https://www.manageengine.com/network-monitoring/what-is-snmp.html
    - https://www.dpstele.com/snmp/tutorial-what-is.php
    - https://www.pcwdld.com/what-is-snmp-and-tutorial
    - https://www.networkmanagementsoftware.com/snmp-tutorial/
    - https://www.digitalocean.com/community/tutorials/an-introduction-to-snmp-simple-network-management-protocol
- Workshop:
    - https://nsrc.org/workshops/2016/afnog-nme/labs/exercises-snmp.html



### 
```
Reference:
	https://www.youtube.com/watch?v=2IXP0TkwNJU
	https://www.youtube.com/watch?v=Lq7j-QipNrI
	https://www.youtube.com/watch?v=qZZuN91pjn4
	https://www.youtube.com/watch?v=fIdDx1c50Dk
	https://www.youtube.com/watch?v=tg47MZdtcAE
	https://www.youtube.com/watch?v=RD8hnhGCFcY

Background info
Terminology

SNMP - Simple Network Management Protocol
Allows monitoring and configuration of networking devices 
OID (Object Identifier):
	Each device that support SNMP has an OID assigned to device's parameters. 
	For a given device, temperature readings will have one OID, fan speed will have another OID.
MIB (Management Information Base) - a text file that allows to translate numerical OID to word based OID (like a host table for HOSTNAME to IP translation).
	- Example: sysuptime.0 is a word based OID which returns the uptime of a system. 
	- OIDs and MIBs a specified in the procut's manual of the device.
	- Look in the produc manual for the device to find MIB Files and OIDs
	- Example: SYNOLOGY-SYSTEM-MIB::temperature.0 translates to  1.3.6.1.2.1.2.2.1.8
	- Typical OIDs:
		- temperature.0
		- Sysuptime.0

The 2 ways to use SNMP:
	- Polling:
		- The monitoring system (Speaks on Port 161, Listens on Port 162) connects to the monitored device via PORT 161, and the monitored device responds.
	- Notifying (Traps):
		- The monitored device sends messages (a.k.a. traps, notifications, informs) to monitoring system by sending OID message via PORT 162
	

SNMP Versions:
	Version1
		- Does not offers encryption.
		- Less secure: uses community string (a special password) instead of "username + password" combination.
	Version 2c
		- Does not offers encryption.
		- Less secure: uses community string (a special password) instead of "username + password" combination.
	Version 3
		- Most secure:
		- Offers encryption. 
uses "username + password" combination. 
```
