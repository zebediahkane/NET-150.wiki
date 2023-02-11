This lab was about looking at ARP (address resolution protocol) in Wireshark. Wireshark allows for network packets to be seen and analyzed. This lab also focused on layers 2 (the MAC address) and the layer 3 IP address interoperate.

To find the default gateway ipconfig /all can be used. 

The packets in packet tracer can be sorted by searching for ICMP in the search bar at the top. This will only show the ping packets. 

ARP is the process of a computer filling out its adress book on a network. The MAC ff:ff:ff:ff:ff:ff is used for ARP and is sent to every computer on the network.

In Wireshark a specific IP address can be searched for. ip.addr == 172.16.250.35 lets you only see the specified IP. I used this to search for my naibors packets.

The command arp -d clears the arp cache. If it does not work you should try netsh interface ip delete arpcache.

This lab went very smoothly for me and I did not run into any issues.

