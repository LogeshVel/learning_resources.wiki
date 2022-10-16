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

# IP Fragmentation

Sometimes, IP will build a packet that's larger than the network can handle. Remember that at first the client has no idea what the lowest MTU is along the network path. The MTU that it has on its local interface might be higher than that. So, for example, imagine that this packet needs to travel across a link that has an MTU of 1400. Perhaps this is to preserve space for other header values, such as a VPN encapsulation. When the 1500‑byte packet arrives at the first router, as long as the packet is not marked with the do not fragment flag in the IP header, the router will be able to break the packet into two separate packets and send them along their way. These packets are called fragments. Each fragment will have IP header values with information on how to reassemble the data once it reaches its destination. In the IP header, as shown here in Wireshark, the Flags field is what controls the fragmentation process. Sometimes we're working with encrypted applications or other services that do not want data to be manipulated or intercepted. For this reason, it's not uncommon to see the Don't fragment bit set in the Flags field. If this bit is set and the Total Length is 1500, it's possible that we could see some ICMP messages from routers indicating that they need to break up the packet, but they can't do so due to this flag. 

![image](https://user-images.githubusercontent.com/69865283/196021041-940b7351-3ab5-471e-9445-54bb5dd2def6.png)

![image](https://user-images.githubusercontent.com/69865283/196021055-75d641d4-2905-4bc6-97ce-2d69b69f05e0.png)

![image](https://user-images.githubusercontent.com/69865283/196021063-1a63633c-b949-4c5a-8acc-694f3c42a93c.png)

![image](https://user-images.githubusercontent.com/69865283/196021075-86f71581-d635-4afc-a0eb-c209b090790c.png)


# IP TTL

![image](https://user-images.githubusercontent.com/69865283/196021237-5220fb75-7b4f-4b0f-a235-f32b22f7c012.png)

The Time to Live field and IP is **not a function of time**, but rather it's a value that's progressively decremented as the packet traverses routers and layer 3 switches. As that packet travels through a network, each router will decrement this value by one. If this value ever goes down to 0 or expires, **the router will drop the packet and reply with an ICMP message indicating that the time to live was exceeded.** 

In the opposite direction of communication, a station will use its own starting full count TTL value when it transmits a packet. The same process will happen in the opposite direction. This way we can have an educated guess as far as how many routers a packet has traveled through. These days, the TTL value usually starts as one of these three numbers: 255, 128, or 64.

If we see a packet that has a TTL of 253 then, we can determine that the TTL likely started at 255 and has been routed twice. Remember, the TTL field is useful to determine how many router hops away a station is. This is one reason why the TTL value is shown when we ping something. It gives us a good estimate of how many routers the packet has traveled through on the return path.

![image](https://user-images.githubusercontent.com/69865283/196021155-852e9fa5-0091-4123-93ac-116e416e3adc.png)

![image](https://user-images.githubusercontent.com/69865283/196021171-b2465b0a-c456-46b9-bb81-08138a666bc9.png)

![image](https://user-images.githubusercontent.com/69865283/196021176-4f76c9f2-2516-4a23-b96a-7c5c9f818483.png)

![image](https://user-images.githubusercontent.com/69865283/196021189-7a10c21b-8931-4cc2-885c-558fa73b2f53.png)

TTL value can start with 

![image](https://user-images.githubusercontent.com/69865283/196021217-eb25edfb-cde7-4f13-b638-554a2c4fb1e0.png)


