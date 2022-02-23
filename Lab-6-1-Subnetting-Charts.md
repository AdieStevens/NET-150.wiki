# LAB Overview 
* We had to create 5 subnets with 192.25.10.0 /27 as the starting network address 
* Had to find the network address of all subnets 
* Had to find the broadcast address of all subnets 
* Then had to find lowest and highest address for each subnets 
# Important Concepts 
* Sense we had two subnets with a total of 30 host we had to break our network into subnets of 30 useable hosts. So we had to break it into 8 networks even though we would not use the last two 
* To find the network address is just the very first host number in that subnet that is split up into 8 networks so if you had the first network group which is 0-31, your network address for that would look something like 192.168.10.0. Then so on with 32, 128, etc... 
* To find your broadcast network you look at the same thing EXCEPT you just look at the very last host number, so again the if you had the first network group which is 0-31 hosts, your broadcast address would be 192.168.10.31 
* So now that we have gotten rid of our network address and our broadcast address, all 30 hosts in between are our usuable host and will be known as our IP address, the lowest one being 192.168.10.1 to the highest one 192.168.10.30  