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
Look up SysLog monitor

Reference:
	https://www.youtube.com/watch?v=2IXP0TkwNJU
	https://www.youtube.com/watch?v=Lq7j-QipNrI
	https://www.youtube.com/watch?v=qZZuN91pjn4
	https://www.youtube.com/watch?v=fIdDx1c50Dk
	https://www.youtube.com/watch?v=tg47MZdtcAE
	https://www.youtube.com/watch?v=RD8hnhGCFcY

	SNMP Manager:
		www.manageengine.com
		https://connect.manageengine.com/groups/snmp-nuts-and-bolts
	Centos:
		https://www.liquidweb.com/kb/how-to-install-and-configure-snmp-on-centos/
		https://www.vpsserver.com/community/tutorials/3933/snmp-master-agent-setup-on-centos-7-4-and-ubuntu-17-04/

Background info
Terminology

Utilities/Tools:
	SNMP Managers:
		snmpwalk (yum install snmp snmp-mibs-downloader)
		ManageEngine SNMP MIB Browser (www.manageengine.com)
			Free and easy to use
			TRAP viewer
			GET/GETNEXT/GETBULK Operations
			Set SNMP Variable Value
			Load MIBs
		

CLI Tricks :
	snmpwalk -Os -c vpsservers -v1 185.181.8.68 SNMPv2-MIB::sysDescr.0
	snmpwalk -Os -c vpsservers -v1 185.181.8.68 SNMPv2-MIB::sysUpTime.0
	/var/lib/snmp/mibs/ietf/SNMPv2-MIB - specifies the attributes you may query

Background:

SNMP - Simple Network Management Protocol
Allows monitoring and configuration of networking devices 
OID (Object Identifier):
	OIDs live with MIBs structures
	Each device that support SNMP has an OID assigned to device's parameters (OID is to a system parameter like MAC address is to ETH IF). 
	For a given device, temperature readings will have one OID, fan speed will have another OID.
	OID is identified by an Object Name.
	OIDs are defined in MIBs
	OIDs are unique and specific to a device.
	OIDs can be scalar or tabular.
	OID is typically a dotted list of integers.
	Each OID is of a data type:
		Counter value
		String
		Gauge
		integer
	Level of access is read/write.
	Examples:
		Interface - Up/Down status, Rx/Tx traffic counters, Errors, Discards.
		Process - Path/ID/CPU/Memory/Instaces
		CPU - Speed/Utilization
		Memory - Total/Used/Free
		Disk - Total/Used/Free
		Each of the above has an OID, an object name (the name MIB translates to OID?) and a data type!
	Looking up OIDs via managementEngine MibBrowser Tool (also see snmpwalk) example - locating sysUpTim from RFC-1213:
		sysUpTime 1.3.6.1.2.1.3
		Iso
			Dod
				Internet
					Mgmt-2
						Mib-2
							System
								sysDescr
								sysObjectID
								sysUpTime
								sysContact
								sysName
								sysLocation
								sysServices
	
	
MIB (Management Information Base; RFC-1213) - a text file that allows to translate numerical OID to word based OID (like a host table for HOSTNAME to IP translation).
	
	- Collection of OIDs.
	- On managed device, the SNMP Agent maintains information database describing managed device's parameters (CPU memory, disk, temps).
	- SNMP Agent retrieves the value of the requested information from the MIB when the SNMP manager requests.
	- MIB defines the Managed Objects that an SNMP Manager may request from the SNMP Agent.
	- MIB consists of Managed Objects identified by OID, and MIBs can be :
		- Standard RFCs
		- Custom/Private parameters povided by the device manufacturer.
	- Example: sysuptime.0 is a word based OID which returns the uptime of a system. 
	- OIDs and MIBs a specified in the product's manual of the device.
	- Look in the product manual for the device to find MIB Files and OIDs
	- Example: SYNOLOGY-SYSTEM-MIB::temperature.0 translates to  1.3.6.1.2.1.2.2.1.8; so is the SYNOLOGY-SYSTEM-MIB::temperature.0 the object name or the word based OID?
	- Typical OIDs:
		- temperature.0
		- Sysuptime.0
	
	

The 2 ways to use SNMP:
	- Polling:
		- The monitoring system (Speaks on Port 161, Listens on Port 162) connects to the monitored device via UDP PORT 161, and the monitored device responds.
	- Notifying (Traps):
		- The monitored device sends messages (a.k.a. traps, notifications, informs) to monitoring system by sending OID message via PORT 162
	

SNMP Versions:
	Version1
		- Does not offers encryption.
		- Less secure: uses community string (a special password; passed in clear text) instead of "username + password" combination ???
	Version 2c
		- Does not offers encryption.
		- Less secure: uses community string (a special password; passed in clear text) instead of "username + password" combination.
		- Introduces GetBulkRequest.
		- Areas of improvement include: transport mappings, protocol packet types, and MIB structure elements
	Version 3
		- Most secure:
		- Offers encryption. 
		- uses "username + password" combination. 
		- Adds security and remote configuration enhancements:
			§ Each SNMP entity has an identifier - SNMPEngineID
			§ Communication possible only if the SNMP entity knows the identity of its peer (TRAPs and NOTIFICATIONs are exception to this rule).
			§ Specifies User-based Security Model (USM)
				□ Authentication Encryption: MD5, SHA; 
				□ Privacy Encryption: CBC_DES, CFB_AES_128
				□ NoAuthNoPriv - communication w/o authentication and w/o privacy.
				□ AuthNoPriv - communication w authentication and w/o privacy.
				□ AuthPriv - communication w authentication and w privacy.
			§ SNMPv3 provides a secure env for systems management by covering:
				□ Addresses issue related to large-scale deployment of SNMP accounting, and fault management.
				□ Focuses on security and administration:
					® Authentication - verifies that messages are from a valid source.
					® Confidentiality - prevents snooping from unauthorized source.
					® Integrity - ensures that a packet content is not tampered.
				□ Discovery Procedure.
				□ Time Synchronization Procedure - facilitates authenticated communication between SNMP Entities.
				□ SNMP Framework MIB - facilitates  remote configuration and administration of SNMP Entities.
				□ USM (User-based Security Model) MIBs:
					® facilitates  remote configuration and administration of security models.
					® Provides authentication and encryption functions (at message level)
				□ VACM (View-based Access Control Model) MIB:
					® facilitates  remote configuration and administration of user access model.
					® Determines whether a node is allowed access to a particular MIB object to perform specific functions (at PDU level).
				□ TSM (Transport Security Mode):
					® Provides a method for authentication and encryption of messages over external security channels thru SSH and TLS/DTLS
				□ Security goals - protection against (google each):
					® Modification of Information.
					® Masquerading.
					® Message Stream Modification (traffic redirection/mirroring?).
					® Disclosure

SNMP AGENT: a device that has SNMP enabled and running.


SNMP OBJECT:
	An SNMP parameters (cpu temp, fan speed, name, uptime, interfaces, routing table) within the device which are accessible via SNMP protocol
	Each object is assigned an OID; example:
		Name OID: 1.3.6.1.2.1.1.5
		Uptime OID: 1.3.6.1.2.1.1.3
		Interfaces OID: 1.3.6.1.2.1.2.2.1.2
		routing table OID: 1.3.6.1.2.1.4.21
NMS (Network Management System)
	A piece of software that can communicate to the SNMP agent thus allowing us to interact with the OBJECTs via 2 ways:
		- Polling via: 
			§ GET requests (Get, GetNext, GetBulk) to fetch the information/statuses of the SNMP Object from an SNMP AGENT.
			§ SET requests to configure the value of an SNMP Object on the device.
		- TRAPs/INFORMs
			§ SNMP AGENT actively notifies the monitor with the SNMP Object statuses
			§ INFORMs are reliable (via UDP, SNMP Agent expects an ack from the monitor and resends the INFORM if ack not received); 
			§ TRAPs are not reliable (via UDP, fire and forget)

Example:
	Typical router configurations:
		configure terminal
		snmp-server community <your community string> rw #(version 2c)
		interface fastethernet 0/0
			ip address 192.168.5.5/24
			no shutdown
	Typical monitor configuration (look up PRTG network monitoring software)
		Launch the MIB browser and set:
			Host ip: 192.168.5.5
			Port: 161
			Community: <your community string>
		Browse thru the MIB Tree to GET/SET 

SNNMP  Commands:
	GET - Retrieves one value from the managed device (sysName, sysUptime)
	GET NEXT - retrieves the value of next OID (used by monitoring tools).
	GET BULK - retrieves voluminous data; ex ifTable
	SET - assign/modify a value of a parameter (ex: temp threshold on a server).
	RESPONSE - the command used to carry back the values, or the signal of actions directed by the SNMP Manager.
	response message from agent to manager which contains the previously request value.
	TRAPS - initiated by the agent to the SNMP Manager on occurrence of an event (LinkUP, FanStatus)
	INFORM - like TRAP but expects ACK from SNMP Manager.

SNMP TRAPS
	Asynchronous notification from agent to Manager about events happening withing the managed device..
	Includes:
		Current sysUpTime
		An OID identifying the type of trap
		Optional variable bindings.
	For traps to be collected, you must specify the destination address.
	MIB contains TRAP configuration variables.
	TRAPs listen on UDP 162
TRAP Versions - SNMPv1, v2c, v3











MIB (Management Information Base)
OID (Object Identifier)

SNMP is part of TCP/IP suite but uses UDP as the Transport Protocol (so what role does TCP play here?).

Main components:
	
	
	
	SNMP Manager
		Collects management info from SNMP Agent on the managed devices (NMS - Network Management System, EMS - Element Management System).
		
	SNMP Agent
		Collects management information about its local environment.
		Stores/retrieves info as defined in the MIB.
		Signals an event to the manager.
	Managed Devices
		Could be any device with IP address and SNMP agent (routers, switch, server)
		
Firewalls - open UDP port 161 (SNMP requests) and UDP port 162 (SNMP TRAPs)
```
