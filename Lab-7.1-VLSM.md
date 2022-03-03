# Lab Background  
* PPC uses the private class B space of 172.16.0.0/16.  Currently all hosts are on the same network which is causing hate and discontent due to network performance impacts (hence, the sacking of Henry).  Here is some information which may help you in designing your subnet scheme.
Mumbai Divisions 
* Manufacturing will need 612 hosts
* Engineering will need 31 hosts 
North American Divisions 
* Sales is the largest division with a host requirement of 1200
* HR needs 10 hosts  
* Accounting will need space for 24 hosts (note gateways are part of this number too)
# Key Concepts From Deliverable #1 
* We needed to fill out a classful subnetting chart 
* First you looked at the host then looked at what CIDR would fit that many host (Which we had a chart for) 
* After that we had to look at what the increment was for that CIDR which was probably the most tricky part of this chart
* After filling out the increments and CIDR from largest to smallest on the chart all I did was take the starting network address and just added the increments as I went down the chart. EX: Sales has a CIDR of /21 it went up in .8.0 increments, so the starting network address was 172.16.0.0, then all I did was add the .8.0 for the next network below making the network address 172.16.8.0 
* After that the rest was pretty easy to go through, first usable host is the first host after your network address
* Last usable host was the very last host before your broadcast address 
* Broadcast address was the very last host of that network before leading into the next one.
# Key Concepts Of Deliverable 2 & 3 
* Now this was part was just a matter of plugging in IPs in the networks they needed to go, sense this was a big network it did take some time, however, I just went over it slowly checking my addresses and gateways making sure they matched 
* The only tricky part of this one was trying to ping another device that was in a different division, in order to do this I had to communicate from one router to another. 
* This I went to one of the Champlain's Tutor session in Joyce 310 and I actually did not use RUN, instead I used static
* In static you have to tell the router where this information is being transferred to which is just the IP of the other router, then you have to plug in what network you are trying to connect with, so in North America Router I plugged in the Engineering and Manufacturing networks and subnet mask. Then for Mumbai Division I did the same thing only plugged in sales, accounting and HR's network ids plus there subnet mask.