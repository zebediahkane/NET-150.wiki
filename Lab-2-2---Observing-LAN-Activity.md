This lab was about using Wireshark to analyze network activity, specifically activity coming from ping commands to both my own computer and an actual web server. Wireshark is a program that allows you to look at incoming and outgoing packets on a network. 

This lab used two commands the ping command and ipconfig /all. The ping command sends some bit of data to an ip address and the ipconfig /all command displays networking data.

The only thing I had some trouble on was figuring out how to find the MAC address of the Default Gateway Router interface. I believe I figured it out by looking at the details of the ping response in Wireshark. It shows the MAC address that the response came from, which when I ping myself, would be the Default Gateway Router interface. 

LAN stands for local area network. 
MAC means media access control and it is assigned uniquely to the device by the manufacture. 
ARP means Address Resolution Protocol which is the way in which ip addresses are mapped to the MAC addresses.
