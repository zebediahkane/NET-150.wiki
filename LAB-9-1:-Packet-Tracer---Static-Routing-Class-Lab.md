In this lab I used a pre made Packet Tracer project to send packets between PCs and set up static routs. When I first tried to ping between networks they did not work. 

I was able to ping inside of my own network because that did not require any static routing. I was unable to ping any other PCs in other networks because my default gateway did not know where to send the packet.

I entered all of the static routing given and based on that filled in the information for R3. I was able to do this because it was very similar to R2 in the way its connections where set up.

Something that I had a bit of trouble with was getting a successful ping between PC0 and PC3 at the end of the lab. I knew that I had done something wrong in the setup of my static routes but I was not sure where. I went through each set that the packet would take and realized that I had mistyped a 1 for a 2. Once I had done this I remembered that I could have probably used trace route to make this much easier. It could have just told me where the issue was instead of manually looking for it.

After that I was able to get a successful ping between the two.