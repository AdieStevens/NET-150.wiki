# Lab Overview 
* We fist were given a network with a multilayer switched assigned to three PCs 
* Then we had to assign IP address and subnet masks to each PC through there config 
* Then we had to assign gateway addresses for our PCs for our data packets to have destinations outside our network 
* Then we needed to go back into config set the interface that each PC is connected to to match the gateway IP 
* We then had to ping PC1 and 2 from PC0 
* After that we ran a simulation 
* In the simulation we pinged pc1 from pc0 and watched over our ping packet, once this was finished and we have successfully pinged these PCs we then clicked on the multilayer switch packet to view our MAC address 
* In here it showed us our MAC address arriving and leaving the switch 
# Important Topics 
* A subnet mask is a 32 bit number used to determine the network component of the IP address. It does this by diving and IP address into a network address and hot address. 
* The default gateway is a router which can  connect your host to networks, the default gateway is the exit point for all your packets that have destinations outside your own network to somewhere else. 
* In our final step of the Lab it is important to know that the two MAC addresses you see are the MAC addresses for PC0 and PC1, they are sent back and forth to each other because basically they are just communicating to one another trying to connect 
# Important Questions  
* How do you set the gateway address on a workstation in Packet Tracer? 
To set a gateway address in packet tracer all you do is choose the PC that needs the gateway, click on it, go to config then to settings and from there there will be a box that say "gateway" right above DNS Server, that is where you will type your gateway. 
* How do you set the IP and subnet mask on different interfaces of a multilayer switch? 
You need to go to the Config of your multilayer switch then click on whatever port you used and type in your IP and subnet mask where it says to.
* How do you enter simulation mode in Packet Tracer?
In the right corner next to realtime there is a button that says "Simulation" you can enter simulation mode through that. 
* How do you set which types of packets you want to see in Simulation Mode?
Click on "Edit Filters" then there will be a selection of packets you can see, for this we just watched our ICMP packets. 
# lab link 
[Simple Routing Lab 4-2](https://docs.google.com/document/d/106BUh1_m2xn70UltNYp4JnBrTCB3oHoSVeO214MNOIk/edit)