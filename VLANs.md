# VLANs Notes 
* VLANs are a group of devices on one or more LANS that are configured to communicate as if they were attached to the same wire, however, they are located on a number of different LAN segments  
* VLANS define broadcast domains in a layer 2 network 
* Traffic cannot get directly to another VLAN (between broadcast domains) within the switch or between two switches, to interconnect two different VLANS, you must use routers or layer 3 switches 
* Switchports need to be configured for the appropriate VLAN when using VLANs 
* Two types of port configurations 
   * Access: An access port is for end devices only. It can only be assigned a single VLAN 
   * Trunk: Trunk ports carry multiple VLANs and are used to connect switches. Allows for the VLANs to span across multiple switches  