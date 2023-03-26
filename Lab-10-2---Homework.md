This lab was about finishing a network in packet tracer by using a combination of static routing and rip routing. 

The first thing that I had to do was download the newest version of packet tracer because I had a 7 version and I needed an 8 version to open the lab.

The first thing that I did was go through and assign all of the PCs the proper IP addresses and default gateways. On the network I used X.0.0.2 for the first PC and would go up from that if I needed to.

I then entered all of the proper IPs for the routers. I made sure that for the PC networks the IP was X.0.0.1, also matching the DGs that I had entered into the PCs. I also had to be careful to not assign the same IP twice for the router networks because they where not always in order from left to right.

I then set up the static routing which went very smoothly and without issue. I checked and I was able to ping PC1 from PC0.

When I tried to set up RIP routing I started to run into some issues. I followed all of the same steps that I had in my lab journal from the RIP lab but none of my ping testing would go through. I tried for quite a while to trouble shoot it but I could not find what I had done wrong. In the end I ended up creating static routes for all of the routers which worked with all of the ping testing the first time.

To set up the VLAN I did some research and came across an article that explained how to set it up. I followed the steps but changed the names and ports to match the setup that I had. I was able to find the VLAN section in my switch and it had my two VLANs.

A VLAN or virtual LAN is a logical overlay network that works to split a physical LAN into smaller logical LANs. This isolates traffic for each VLAN.

To create the VLAN I took these steps:
Switch#config terminal
Switch(config)#vlan 10
Switch(config-vlan)#name zeb
Switch(config-vlan)#vlan 20
Switch(config-vlan)#name kane

Switch>enable
Switch#config terminal

Switch(config)#int fa0/1
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 10

Something I am going to do some more research on is if there is a way to tell what components are connected to which ports on a router. I think this would make it easier to set up network connections.
