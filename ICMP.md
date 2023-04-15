[ICMP](https://cybersecuritynews-com.cdn.ampproject.org/c/s/cybersecuritynews.com/icmp-protocol/?amp)


**The ICMP packet does not have source and destination port numbers because it was designed to communicate network-layer information between hosts and routers, not between application layer processes.**

- ICMP is Layer 3 protocol (IP layer)

![image](https://user-images.githubusercontent.com/69865283/196322867-09e398d7-37d0-4b8b-8dc8-4af29b9e7a76.png)


![image](https://user-images.githubusercontent.com/69865283/196032480-8b628f46-4570-47d0-9967-4d9d506ec876.png)


![image](https://user-images.githubusercontent.com/69865283/195748965-f572c143-6d0b-4668-a1d7-6b99e5458306.png)

***

# Types

![image](https://user-images.githubusercontent.com/69865283/196032624-620985eb-2442-4c8b-84e2-73c23a4325c2.png)

# Codes

![image](https://user-images.githubusercontent.com/69865283/196032679-8bb396c5-623f-4120-8967-436e712f9f69.png)

![image](https://user-images.githubusercontent.com/69865283/196316535-1e323478-75ab-4e7c-ab3c-72bbde9a7862.png)

![image](https://user-images.githubusercontent.com/69865283/196321263-3d4db988-ba86-4768-b9ed-e81775846953.png)

![image](https://user-images.githubusercontent.com/69865283/196582823-77a29e5c-c821-4a27-a8f7-49d04ffb81ed.png)

![image](https://user-images.githubusercontent.com/69865283/196585479-18d2d3ec-87ed-479a-b971-3bcfd7514a2e.png)


# Destination unreachable

![image](https://user-images.githubusercontent.com/69865283/196032532-57f04df7-1ec6-4a83-9a2d-af37a6e8b854.png)


Network unreachable means, there is no route to the target network itself. (ex: 10.10.10.0/24 network has no route)

Host unreachable - the network is reachable and able to get into the network but in that network we are not able to find the target Host. (seems the host is not reachable. Ex: 10.10.10.10)

Port unreachable - we could find the network, and get into the host but the host transport layer port is not available.

Fragmentation needed - this means the packet size exceeds the MTU but when the router tries to fragement it, router saws that the Don't Fragment bit is set so the router replies with the Destination unreachable with the Fragementation needed message.

# PCAP

## ICMP Echo-request

- The **Identifier** is often used by operating systems to identify the process or daemon that originated the traffic. Suppose you and I were both logged into the client. Together we would each have our own shell process. So if we pinged the remote server at the same time, our identifers would be different. This is how the operating system differenciates the replies to their original requests at a process level. 

- The **sequence number** serves a similar purpose as the identifier, except that it differenciates the replies to their original requests at a packet level once the identifier is matched. To specify the process that originated the Echo request, the sequence number measures which exact echo request, received the replies in which did not. Some networks may deliver packets out of order, which is why this field is important. 

- I need to briefly mention what this **BE, LE** monkey business is all about. B. E and LE refer to the endians of a machine, BE meaning **Big endian** and LE, meaning **Little endian **. Endian is the order in which bytes are stored in the CPU. 
Big Endian stores more significant bytes first, that is to the left. Little Endian stores the most significant bytes last to the right. The Different CPU hardware uses different formats.

### Endians

Big Endian - Starts placing the values from the MSB

Little Endian - Starts placing the values from the LSB

![image](https://user-images.githubusercontent.com/69865283/196315170-25ac79a2-f6e2-4441-aa2f-b7f2f60a404b.png)

![image](https://user-images.githubusercontent.com/69865283/196315486-e4663189-5ad4-4463-b951-ca30127ebb6c.png)

![image](https://user-images.githubusercontent.com/69865283/196311446-abf59796-f30b-4262-acbf-7cd0af374d8c.png)

## ICMP Echo reply

![image](https://user-images.githubusercontent.com/69865283/196316023-41980243-fa1e-42aa-ae69-3d0b0affdbad.png)




If you are interested, here is a [full list with all ICMP codes and types](http://www.iana.org/assignments/icmp-parameters/icmp-parameters.xml).

***

# Example

## Echo request and reply

![image](https://user-images.githubusercontent.com/69865283/195749012-a190075d-4174-4865-a4b0-a9078414a3d5.png)

![image](https://user-images.githubusercontent.com/69865283/195749037-9356fea7-cf94-4df4-96e9-0f3074814e33.png)

**Echo request and reply type of ICMP has no codes**


***

## Destination Unreachable

![image](https://user-images.githubusercontent.com/69865283/195749083-11a79c61-53cf-4123-a6d3-fb3a0e756e00.png)

![image](https://user-images.githubusercontent.com/69865283/195749104-b6be8e1c-987b-4929-8d06-1e60d96c9903.png)


***

## Traceroute

It traces the route from the source to the destination.

**Traceroute works by using the IP TTL. Starting from 1 it increases the TTL to traverse the network. It uses the UDP port 33434 and also increaments this value by one for the next time**

> Traceroute uses UDP port with no Application data (payload) and gets the ICMP message back(either TTL execeeded from the intermediate host or port unreachable from the target host - if target is reachable) and notes the host in the table

- First sends with the dest UDP port 33434 and TTL as 1. The Default gateway will drop that packet and sends the ICMP TTL exceeded msg. Now our machine makes the note of that 1st host from the rply packet.

- Now, increments the TTL and port by one.(TTL 2, Port 33435). Now the second host will drop the pkt and sends the TTL exceeded msg. Our machine makes note of the second host from the reply packet.

- By doing so.. at the end the TTL value is enough to hit the destination, if the destination is reachable then the dest host will try to read the packet and it saws the Dest port and it will reply with the Port unreachable (since it won't listen on that port). Once getting the reply packet Traceroute cames to know that the destination host is reachable but the port is closed.

![image](https://user-images.githubusercontent.com/69865283/195749138-dbaa0a34-f826-4412-97ca-50beffdfc88c.png)

![image](https://user-images.githubusercontent.com/69865283/195749159-00535b29-5146-46b5-9de8-cb92903d78e8.png)


![image](https://user-images.githubusercontent.com/69865283/195749188-ca9b396b-057c-4eee-80f6-da62f5447c1b.png)


![image](https://user-images.githubusercontent.com/69865283/195749208-e73ea279-d73f-45dd-829c-79adfa272ecc.png)

![image](https://user-images.githubusercontent.com/69865283/195749226-a00848fb-73c3-42cc-9d41-aa0b37f45617.png)

![image](https://user-images.githubusercontent.com/69865283/195749253-33731dd0-f017-4c9b-a45e-1751c8966585.png)

## ICMP debug logs

Note: this client is Cisco IOS router

![image](https://user-images.githubusercontent.com/69865283/196319903-0a7a8712-14f2-45a0-8a2c-207804242577.png)

![image](https://user-images.githubusercontent.com/69865283/196319928-0e3a0315-922b-456b-a61c-48bb83ee3cc1.png)

## UDP traceroute probe pcap

![image](https://user-images.githubusercontent.com/69865283/196320156-45bc368f-5838-4c41-aacb-bb5630435615.png)

### TTL exceeded pcap

**We can clearly see that the ICMP packet just cuts and paste the corresponding UDP probe packet in the reply(encapsulates).**

![image](https://user-images.githubusercontent.com/69865283/196321384-fdae5349-b823-4e88-bffd-97c07ebb455b.png)

### Traceroute Port-unreachable

![image](https://user-images.githubusercontent.com/69865283/196321781-1ae5ebb9-be54-4961-941e-b0814db633af.png)

![image](https://user-images.githubusercontent.com/69865283/196322949-51354244-8398-4d8b-ba89-c9caf3f95a65.png)


***

# Fragmentation

![image](https://user-images.githubusercontent.com/69865283/196578646-0d578cd3-e39c-4fa2-9213-0c38fc8ce2d6.png)

- If a large packet with DF set to zero arrives at a router that has an egress link with an empty you smaller than the packet, the router will break the pack **it up into fragments**. Since each fragment is a new IP packet, the target host has to **reassemble **them once they're all received. The fragments have identifiers, known as **offsets **that specify their sequence for reassembly. 

- Now imagine that same large packet arrives at the router with DF set to one. The router is no longer allowed to fragment this packet. The router will do one of two things. It could send a **packet to big unreachable** back to the sender, which is usually the preferred behavior. This packet indicates that the packet was too large and fragmentation was required but was disallowed because DF was set toe one in plain English. The packet says Look, I want to route this packet but I can't fit it over my link and you specifically told me not to break it up. The alternative behavior is for the router to silently discard the packet which happens when ICMP unreachable Sze are filtered from the network


![image](https://user-images.githubusercontent.com/69865283/196579157-47e86ca3-9379-4921-81f4-10ad48eae63e.png)


## ping with mtu(mtu discovery)

we can use the below command to find whats the MTU size along the path to the destination. If we send large MTU size then it will timeout so we have to try different scenarios to find the exact MTU of the Path to the destination.

This method is called ping bracketing. Try to guess the value from some value. If the ping success in that value then add some even value to the MTU if again sucess repeat the step. if the ping fails reduce the MTU to half from the added even value.

Ex:
1500 default MTU starting from here.

If ping sucess with 1500 then i will add 100 to it. packet size is 1600 if ping failed, reduce the size to half of the added value now size is 1550. try to ping success? or not? repeat the step.

![image](https://user-images.githubusercontent.com/69865283/196580359-041023a1-075b-4bd8-8212-347de5d64fce.png)

## ping sweep(mtu discovery)

![image](https://user-images.githubusercontent.com/69865283/196581207-8d3f270f-e83b-448f-a80c-47f80bbb1fda.png)

![image](https://user-images.githubusercontent.com/69865283/196581685-8059dca3-59c1-4880-8d1c-88622f33515e.png)


Here in the sweep each time we have increased our size from min to max to find where the ping is failed. So we came to know that the the exact MTU size.

- 1492 is the MTU size

Cross verifying using the Ping bracketing

![image](https://user-images.githubusercontent.com/69865283/196581808-ff0b2afc-95f3-47cd-a71d-36b872bf7a1d.png)


# traceroute - admin prohibited

If the firewall drops our UDP probe packet then we could see this. But if the firewall silently dropped our packet (without notifiying us) then we only see the * * * which is timeout.

![image](https://user-images.githubusercontent.com/69865283/196584451-9b166086-7107-4c8e-9c75-a38b066cec07.png)


# ICMPv6

## IPv6 Neighbour Discovery - ND

NS - Neighbor Solicitation

ND is just like IPv4 ARP. The Machine comesup and it assigns its own Link Local IPv6 address and checks for the duplicate in the network. It will ask the network anyone having this IPv6 Linklocal address.. if no one replies for that request then it assumes it is unique else if someone sends response then the machine will know its the duplicate it will comeup with another IP.

**This process is known as Duplicate Address Detection (DAD)**

![image](https://user-images.githubusercontent.com/69865283/196719413-0ea34371-2b87-4a10-860d-0cf0cf19d997.png)


Now to know the MAC address of the client whose IP is know the exact ARP happens in the name of NS.

We will get the reply as NA(Neighbor Advertisement)

![image](https://user-images.githubusercontent.com/69865283/196720922-e5f2e2f0-37c6-4f18-bbb2-eb9c65450752.png)


## Non Link Local communication

RS- Router Solicitation

RA - Router Advertisement

Now for the IPv6 clients to communicate to the Server that resides in another network, it needs to find whether its default gateway supports IPv6 commnication it will send the ICMPv6 RS that asks for the Routers that support the IPv6. 

The Routers responds with the ICMPv6 RA.

And the machine derives its IPv6 using SLAAC and then sends the data.

**The RS is needed when hosts are trying to perform slack to dynamically determine their route.**

> More about IPv6 in future i will have separate page for that

![image](https://user-images.githubusercontent.com/69865283/196723815-2e4f0fe9-52ef-475e-9646-4c9dd3740a86.png)

# PCAP

## NS - DAD

![image](https://user-images.githubusercontent.com/69865283/196729120-a33da3af-ef9e-4a23-bb63-5c1da61ba555.png)

## NS - ND

![image](https://user-images.githubusercontent.com/69865283/196729425-2f779e06-d5ae-4a57-88ee-9bc53a66153c.png)

## NA

![image](https://user-images.githubusercontent.com/69865283/196729948-08e8c71c-ee8c-4e7f-8574-c62093f29641.png)

## RS

ff02::2 is a router multicast group ip

![image](https://user-images.githubusercontent.com/69865283/196994457-dacdf1bd-7f91-4356-9352-7fe324e315e8.png)

## RA

![image](https://user-images.githubusercontent.com/69865283/196995016-4646f374-3bb7-47d9-837e-f2ebca0e0033.png)

![image](https://user-images.githubusercontent.com/69865283/196995245-2552dda5-a46d-4d5c-a346-cc2d7267384d.png)


## IPv6 Ping

same process as IPv4

![image](https://user-images.githubusercontent.com/69865283/196996578-87ce6f5c-1639-4fce-bb04-d1d047009f2f.png)

![image](https://user-images.githubusercontent.com/69865283/196996666-6743f4eb-6b0b-4ec5-981c-b32ba70ad2e6.png)

## IPv6 Traceroute

Same process as the IPv4

### UDP Probe

![image](https://user-images.githubusercontent.com/69865283/196997138-bd85c12c-41f6-47ee-81fc-1cdd8fba0d92.png)

### HOP Limit exceeded

![image](https://user-images.githubusercontent.com/69865283/196997319-5eff2d4b-9ad6-4afd-8091-50306d8aae2d.png)

### Port Unreachable

![image](https://user-images.githubusercontent.com/69865283/196997537-9a095aed-310f-4682-a306-4f6d1d253103.png)


# IPv6 Fragmentation

![image](https://user-images.githubusercontent.com/69865283/196998021-5ce7bf35-cadb-4cb5-b6bb-14d7f6da9f68.png)

a note on the wireshark column titled Payload Length. In IPv4 the length field of the packet measures the length of the whole IPv4 packet, including the I P header, which is typically 20 bytes.

In IPv6 the length field only includes the payload size, so we need to add the typical 40 bytes IPv6 header size to see the actual IPv6 packets size.

The first set of ICMPv6 ping packets haven't IPv6 packets size of 1400 which is 1360 plus 40.

The next ICMPv6 echo request has a total IPv6 packet size of 1401 which is slightly too large to fit through this demo network.  


![image](https://user-images.githubusercontent.com/69865283/196998640-376d0d52-6fec-474b-ba5b-1c02fd058cda.png)

# ICMPv6 Admin prohibited

![image](https://user-images.githubusercontent.com/69865283/197000713-9b6115f8-3e17-4870-9a00-ca40e538b3c8.png)









