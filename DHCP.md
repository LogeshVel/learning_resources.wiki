DHCP - Lease
https://www.linkedin.com/pulse/deep-dive-dhcp-lease-time-client-behavior-lasya-gayathri-muramalla-yohhc

## DHCP INFORM

https://www.linkedin.com/advice/3/what-dhcpinform-message-how-can-you-use-dhcp-qrhjc

PCAP: https://www.cloudshark.org/captures/19585c567c37

A DHCPINFORM packet is a type of DHCP (Dynamic Host Configuration Protocol) message that a client sends to a DHCP server to request additional configuration parameters, like DNS server addresses or gateway information, without requesting a new IP address lease. It's used when a client already has an IP address, potentially from manual configuration or another DHCP server, and needs supplementary network settings. The server responds with a DHCPACK message containing the requested information. 

Here's a more detailed explanation:

**DHCP Basics:**

DHCP automates the process of assigning IP addresses and other network configuration parameters to devices on a network. Typically, a client goes through a four-step process (DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, DHCPACK) to obtain an IP address lease from a server. 

**DHCPINFORM Purpose:**
Sometimes, a device already has an IP address, perhaps through static configuration or another DHCP server. In such cases, the device might need additional information, like DNS server addresses, gateway information, or custom options. Instead of going through the entire DHCP lease process, it can send a DHCPINFORM message to a DHCP server. 

**DHCPINFORM Process:**
The client sends a DHCPINFORM message to the server, requesting specific configuration parameters. 
The server receives the DHCPINFORM and, if it has the requested information, sends back a DHCPACK message. 
The client receives the DHCPACK and uses the provided information. 

**Key Differences:**
Unlike a standard DHCP request, the client sending a DHCPINFORM does not need to renew or release its existing IP address lease. 
The server doesn't need to update its lease database when responding to a DHCPINFORM. 

---

In the DHCP Discover process, the host asks for the Subnet mask, Router(Default Gateway) , Domain Name Server in the OPtions

![image](https://user-images.githubusercontent.com/69865283/196035596-4d78da91-5752-47a5-8bc5-6edf41b8669f.png)


![image](https://user-images.githubusercontent.com/69865283/196033815-a131a1c6-439c-4d2a-ae3c-292ea734855f.png)

![image](https://user-images.githubusercontent.com/69865283/196033824-5eb35c25-6355-48e1-a29f-a505b7ddd9f7.png)

![image](https://user-images.githubusercontent.com/69865283/196033870-2f26d8f3-7e6b-41d6-ae10-bcb07d540996.png)

To check whether only that PC has that IP address it will send the ARP request for its own address. If it gets the ARP reply then that Host knows that another host exists with the same ip and it has the duplicate address and it will inform the DHCP server to get the new ip address by **Decline and DORA Process**. 

If there is no response for the ARP request then the client knows that it has the unique IP and it sends out the Gratuitous ARP to say that he has this IP and its mac(just advertising itself)

![image](https://user-images.githubusercontent.com/69865283/196033916-8551c561-7c22-4365-bc26-843e10c49b99.png)

![image](https://user-images.githubusercontent.com/69865283/196034088-20ac9a69-25c5-454f-8fea-1ef9daa9a0e7.png)

Typically, after a client is assigned an address, it will validate that it's the only one with that address by sending out an ARP request for its own address. If it hears back from another device with the same address, it will know that this address is a duplicate, and it will inform the server that it needs a new address. To do this, the client will send a **DHCP decline** to the server, indicating that the offered address is already in use on the network. The servers should mark this address as assigned and move onto the next one in the dynamic pool. 

In the DHCP process, the server will indicate to the client the length of time the address will be assigned. After this amount of time, the IP address will be released back into the dynamic pool for reassignment. At any point during the lease, the client has the ability to renew the lease and keep the same IP address as long as it's still available, or the server can tell the client when to request a renew.


The DHCP sequence is

- Discover
- Offer
- Request
- Acknowledge

# Discover - Broadcast

In this Discover, the Client reaches for the DHCP server via Broadcast.

When a client is trying to set itself up, it know’s NOTHING about the network it is on. Therefore it has to send it’s message by **broadcast** as it does not know what IP address the DHCP server is currently on.

Therefore it broadcasts the Discover so that any and all DHCP servers on the same LAN segment can offer an IP address.

Likewise at the Request stage, the client still hasn’t finalised it’s network information, so it again has to **broadcast the Request packet.**

![image](https://user-images.githubusercontent.com/69865283/196068393-c0c84eb6-61ab-419b-a6e1-e8913d0b86c0.png)

*Here the Broadcast flag is not set so it asks the Servers to Unicast the Offer and Acks


# Offer - Unicast or Broadcast

The Offer is sent by the DHCP Server. It can be either Unicast or Broadcast, which depends on the **Bootp flag** set by the Client in the Discover request. If the **Broadcast Flag** under the **Bootp Flags** of the Discover request by the client is set then the response (Offer and ACK) from the Server will be Broadcast. If that flag is unset (0) then the Offer and ACK from the DHCP server will be a unicast.


*Here, the DHCP Offer is Unicast.
![image](https://user-images.githubusercontent.com/69865283/196068701-dae1c083-9f36-4b5e-b77b-2381ef52a677.png)


# Request - Broadcast

Based on the offers from the multiple DHCP servers the Client selects an offer and sends the Request in Broadcast



![image](https://user-images.githubusercontent.com/69865283/196068931-8f6312d7-d7a8-46cb-b3e5-dbb8f67bed10.png)


# Ack - Unicast or Broadcast

The Server then acknowledges with the DHCP request of the Client either via Unicast or Broadcast depending the Bootp Flag set at the Discover request.

![image](https://user-images.githubusercontent.com/69865283/196069120-517fa627-25d1-42ac-a666-d895bef34016.png)





# DHCP Server Hostname

![image](https://user-images.githubusercontent.com/69865283/196035652-990f71ed-c9fd-49ca-8720-ba59fab3ff8f.png)



