This lab was about ARP in packet tracer using a switch and PCs. I created a network in packet tracer with a 2950 24 switch and four PCs. Then conected them all and ran commands.

ARP stands for Address Resolution Protocol and it is how a computer gathers MAC addresses. 
In the switched CLI, Command Line Interface, Switch> can be turned into Switch# by entering the command enable.
The command show mac-address-table can be used in a packet tracer switch to show the MAC addresses.
The command arp –a can be used in the desktop > command line in a packet tracer PC to se the arp table. 

An issue that I ran into in the lab was one of my computers seeming to not work correctly. I went back through the steps and found that for the setup of PC 01 I had entered the IP and netmask into the config tab's gateway and DNS server area. I removed this and moved it into the FastEthernet0 and it worked as expected.

A second issue that I ran into was the show mac-address-table only showing three entries when there should have been four. I fixed this by going back through and pinging from the different machines until it appeared.

There was an area that I was confused on. In the PCs there was two MAC addresses. I put down the first one in the lab but was still wondering why there was two. 