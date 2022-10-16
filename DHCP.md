In the DHCP Discover process, the host asks for the Subnet mask, Router(Default Gateway) , Domain Name Server in the OPtions

![image](https://user-images.githubusercontent.com/69865283/196035596-4d78da91-5752-47a5-8bc5-6edf41b8669f.png)


![image](https://user-images.githubusercontent.com/69865283/196033815-a131a1c6-439c-4d2a-ae3c-292ea734855f.png)

![image](https://user-images.githubusercontent.com/69865283/196033824-5eb35c25-6355-48e1-a29f-a505b7ddd9f7.png)

![image](https://user-images.githubusercontent.com/69865283/196033870-2f26d8f3-7e6b-41d6-ae10-bcb07d540996.png)

To check whether only that PC has that IP address it will send the ARP request for its own address. If it gets the ARP reply then that Host knows that another host exists with the same ip and it has the duplicate address and it will inform the DHCP server to get the new ip address by **Decline and DORA Process**. 

![image](https://user-images.githubusercontent.com/69865283/196033916-8551c561-7c22-4365-bc26-843e10c49b99.png)

![image](https://user-images.githubusercontent.com/69865283/196034088-20ac9a69-25c5-454f-8fea-1ef9daa9a0e7.png)

Typically, after a client is assigned an address, it will validate that it's the only one with that address by sending out an ARP request for its own address. If it hears back from another device with the same address, it will know that this address is a duplicate, and it will inform the server that it needs a new address. To do this, the client will send a **DHCP decline** to the server, indicating that the offered address is already in use on the network. The servers should mark this address as assigned and move onto the next one in the dynamic pool. 

In the DHCP process, the server will indicate to the client the length of time the address will be assigned. After this amount of time, the IP address will be released back into the dynamic pool for reassignment. At any point during the lease, the client has the ability to renew the lease and keep the same IP address as long as it's still available, or the server can tell the client when to request a renew.

# DHCP Server Hostname

![image](https://user-images.githubusercontent.com/69865283/196035652-990f71ed-c9fd-49ca-8720-ba59fab3ff8f.png)



