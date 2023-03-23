This lab was about setting up rip routing v2 on an example Packet Tracer network. 

Overall this lab went pretty well and I did not have than many issues as I was doing it. 

One issue that I had was when I entered config into the R2 it gave me a prompt that said: Configuring from terminal, memory, or network [terminal]?. I typed terminal and it seemed to keep working like it should. I did this with all of the routers.

I was able to ping PC3 from PC0 after I entered all of the network information. It wasn't so much of a problem as something I noticed. When I was ponging the PC's the first time I accidentally clicked on another window. This made the pinging error but when I tried it again it worked great.

When I entered show ip rout it brought up a lot of information that I did not understand. It would be interesting to learn more about what all of the information meant. From what I found it is split into a few parts codes, default route, and route. The codes are a key for what all of the different codes mean. The default route is what the router will default to if it does not know the proper route. The last part is all of the routes that the router has stored.

This was much easier and faster to do than the static routing. 

Rip routing is a dynamic routing protocol that will automatically update the router's routing tables making it much easier to set up network connections.

The steps I took to create dynamic were:
CLI tab, enter, enable, enter, config, enter, enter, router rip, enter, version 2, enter, network <IP>, exit