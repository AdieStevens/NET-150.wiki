# Sending a packet 
* Look up recipient address, this would be there Domain Name System (DNS) 
* Then convert hostname to IP address ‘
* Then encapsulate, meaning prepend bits for recipient and sender IP address to data 
* Then you send that packet to the NIC 
* NIC: Network Interface Controller 
* Then it gets sent to local router or your default gateway 
* Using the gateway the router sends packet to next router, knows to do this by using the network part of the IP address 
* Then goes to local router of receiver then uses host tpart of IP address and MAC address 
# Postal Analogy 
* We need systems to be connected 
* We need nodes on network to have the physical address that is used to send and receive to the next node 
* Network adapters will only listen to packets address to its MAC address 
* Need to have unique networks to identify and nodes with addresses so that senders and receivers can understand 
* Easy way to think about it is; IP address is basically like a postal codes
* We need devices to connect different networks 
* Routers must have interfaces on 2 or more networks so it can pass data between them 
# Open Systems Interconnection (OSI) 
* Network protocol framework that uses 7 layers 
* Each of the layers define a different stage that data must go through to travel from a device to another network 
1: Physical Layer 
2: Data Link Layer 
3: Network Layer 
4: Transport Layer 
5: Session Layer 
6: Presentation Layer 
7: Application Layer 
* Application Layer: The data that the computer is sending or receiving (body of letter)
* Presentation Layer: Compression, encryption, other encoding
* Session Layer: Session setup and teardown so like the tracking number
* Transport Layer: Port numbers tell the receiver what application the data is for (http, email, ssh). The internal routing information on the letter so where it is sent. 
* Network Layer: IP addresses of sender and receiver 
* Data Link Layer: Defines how the packets get onto the media, is it ready, when is it safe to send  
* Physical Layer: Physically send the bits over media, so the service it uses (Copper wires, fiber optic, radio waves) 
* So why does the OSI matter? Because it makes our life a lot easier, and can help fix a lot of problems and know exactly where those problems are coming from


