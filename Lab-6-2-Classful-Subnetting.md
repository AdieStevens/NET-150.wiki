# Important Things to Know 
* Our CIDR was /27 so we our network was split up into different groups each with 32 usable IPs. 
* The first usable IP address had to be assigned to the router 
* After assigning that IP to the router we now used that same IP as our default gateway 
* Then after that I used the next two usable host IDs to put as my IP address in my two computers in my network 
* Only thing I had to look out for in this lab was my subnet mask, sense our CDIR was /27 I then had to change my subnet from its usual 255.255.255.0 to 255.255.255.224
