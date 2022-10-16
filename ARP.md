# ARP

**ARP request is Layer 2 broadcast. Since it knows the IP but needs the MAC of the host who is having that IP so its L2 Broadcast**

**Where as the ARP response is unicast. since the reciver knows the sender**

But this not the scenario always, sometimes the ARP request might be unicast as well.. Image a scenario where the Host A resolves the MAC using the ARP request broadcast and response unicast. After the time out or before the timeout going to occur the **Host A sends the ARP unicast request to check whether the Host B is still there or not. So it uses ARP unicast request. _But still the Target Mac address in the ARP payload is 00:00:00:00:00:00_**

![image](https://user-images.githubusercontent.com/69865283/196020208-a4c43c41-bffd-46ec-8346-82f5c3ad6a81.png)


![image](https://user-images.githubusercontent.com/69865283/196019372-5d78191a-04a4-40db-8aca-2077767656db.png)

![image](https://user-images.githubusercontent.com/69865283/196019385-ff460159-53e3-4caa-bafd-3d6126dbe61c.png)

![image](https://user-images.githubusercontent.com/69865283/196019413-02ef35b6-9fb8-4679-ace2-62d60e10bffa.png)

![image](https://user-images.githubusercontent.com/69865283/196019430-ad830bfc-c80d-4115-b164-2881bee92a25.png)

![image](https://user-images.githubusercontent.com/69865283/196019435-4737a140-dc75-4d8b-b44c-61bf5c932d31.png)

![image](https://user-images.githubusercontent.com/69865283/196019439-3865d8a9-945f-4fe2-a5fa-d8d945768a9b.png)

![image](https://user-images.githubusercontent.com/69865283/196019469-b7ffbd7b-1b20-4e6d-813c-6e61877ea291.png)

[Proxy ARP, Gratuitous ARP](https://www.practicalnetworking.net/series/arp/address-resolution-protocol/)

[ARP video](https://www.practicalnetworking.net/series/arp/arp-in-5-minutes/)

Ipv6 doesn't uses ARP. It uses neighbor discovery

