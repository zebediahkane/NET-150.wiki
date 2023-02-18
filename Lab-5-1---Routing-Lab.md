This lab configuring networks to observe a packet being sent, while keeping in mind the role of the default gateway.

I started the lab by configuring the network using Packet Tracer. I remembered the important step from the last lab where I had to turn on the ports in the router itself for the connection to be made. 

A default gateway is a device that regulates the traffic in and out of a network. This is typically a router. It also stops ARP broadcasts from leaving the network.

I set up all the devices with their own IP addresses. I got it to work but I think it would definitely be good to do again because I'm not entirely sure how I got everything to work together. My ping request worked the first time I tried though. 

I gave the router the IP for port 1, 2, and 3 as 192.168.1.1, 192.168.1.1, 192.168.2.1, and 192.168.3.1. I then set up the computers with the IP of their port but changed the last part to be one higher. For example on port one I made the first computer have the IP of 192.168.1.2. On the computers I also had to specify the IP of the default gateway, or the router.

I set up the sniffer and it did intercept packets but changing between a router and a switch kept the information that the sniffer got identical. I think there was supposed to be some difference but I could not find any. 

