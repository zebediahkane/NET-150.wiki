In this lab I used Wireshark to monitor traffic as I pinged 8.8.8.8. I then was able to look through the packet and find the destination and source address. 

The only command that I used in this lab was the ping command which lets you request a response from a URL or IP.

The only trouble I had was at the begging setting up Wireshark. I forgot to set it to Ethernet 3 so I was seeing no packets. My partner helped me though and I fixed it.

To capture the packet in Wireshark I filtered for ICMP to only see the packets related to pinging. Then once I pinged 8.8.8.8 I double clicked on the first packet. Then I expanded Ethernet II to find the MAC addresses.

Wireshark is a program that lets you monitor incoming and outgoing network traffic. 
ARP stands for Address Resolution Protocol which is a way of mapping dynamic IP addresses to a physical device MAC in a LAN.
Routing is the process of finding a path through a network.

