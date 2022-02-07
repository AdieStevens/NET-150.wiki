* First we went into packet tracer and connected 4 different PCs into onto on network 
* Connecting different PCs onto one network just means that they are all connected to the same LAN and all hit the same gateway 
* In order to do this we had to assign IP addresses to all 4 different computers each starting with 10.10.10.XXX and the last 3 digits of the IP is how we differentiate the different PCs 
* We then had to connect these PCs to the switches using the ethernet straight-through cable and connected them into different ports of the switch 
* We then had to test the ping to make sure all PCs could ping each other, mine worked first try, however, it is not uncommon to run into problems and for those who did had to trouble shoot 
* For those who had to trouble shoot had to go to the config of each PCs and make sure they had the right IP typed in or the right submask typed in or else it would not work 
* Once we have made sure all the pings worked we went to the switch and selected CLI (Command Line Interface), from there we made sure we were in admin mode and then looked up what are mac address table looked like (To do this we typed "show mac-address-table" 
* From there it showed us the mac address of each of our PCs and what port they are in to show us that we have successfully created our small network