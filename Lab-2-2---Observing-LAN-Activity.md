This lab was about using Wireshark to analyze network activity, specifically activity coming from ping commands to both my own computer and an actual web server. Wireshark is a program that allows you to look at incoming and outgoing packets on a network. 

To start wireshark you click the little fin in the top left. You can filter by protocol in the search bar above that. It can be stopped by clicking the red button next to the fin.

This lab used two commands the ping command and ipconfig /all (or ip route show (linux)) this can be used to get default gateway and MAC address. The ping command sends some bit of data to an ip address and the ipconfig /all command displays networking data. The ping command also had to do with ICMP (Internet Control Message Protocol) in wireshark which is what ping commands are sent as.

The only thing I had some trouble on was figuring out how to find the MAC address of the Default Gateway Router interface. I believe I figured it out by looking at the details of the ping response in Wireshark. It shows the MAC address that the response came from, which when I ping myself, would be the Default Gateway Router interface. 

LAN stands for local area network. 
MAC means media access control and it is assigned uniquely to the device by the manufacture. The first half is related to the manufacturer and the second is device specific.
ARP means Address Resolution Protocol which is the way in which ip addresses are mapped to the MAC addresses.
NIC is the network interface card and it connects the computer to external networks.

I was able to get the default gateway which is the access point on a computer which is typically the router.
