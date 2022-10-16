Here we see the structure of the IP header values.

![image](https://user-images.githubusercontent.com/69865283/196020903-5e7421a9-819f-4756-952d-d0a39a4fecac.png)


We can see 

- the version of IP, which is almost always the value 4, 

- the header length value, 

- the DiffServ Code Point value, and 

- the Explicit Congestion Notification fields. 

Among these first four fields, the one you'll probably be using the most to troubleshoot is the **DSCP, or DiffServ, field**. 

This is where markings for packet priority are made. 


- Total Length is another important header value. This shows you how much data is encapsulated in this packet, including the header itself. This value is useful when we're troubleshooting issues with MTU on the network, which can affect us when a packet is too large to be transmitted across a network segment. 

After this, we have 

- the ID number of the packet. This number is either randomized, or it will increment sequentially. The point of this header value is to be able to uniquely identify a specific packet from a station. This helps when tracking down whether a packet is duplicated or not, and it can help the fingerprint application traffic behind load balancers. 

Next, 

- the Flags field, and this is used to indicate if fragmentation is allowed or not for this packet. Now, some applications may mark a packet so that it won't be broken up by the network under any circumstances. This could cause an issue if the packet has to traverse a network connection with a lower MTU than the packet size. 

- Time to Live field. With just a glance, we can determine how many routers or layer 3 switches a packet has hopped through on its way to its destination. 

- The Protocol field tells us which protocol is coming up next in the data payload. This is where we can look to see if the ICMP, UDP, TCP, or some other header is next to be dissected. Wireshark uses this field to know which protocol dissector to bring up next


