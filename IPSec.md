![image](https://user-images.githubusercontent.com/69865283/197087858-db74b287-1bdc-4b9d-ae0f-502819c0b1fe.png)

![image](https://user-images.githubusercontent.com/69865283/197087958-1785af2c-57bf-4e97-b2d4-019221553cfa.png)

# CIA Triad

![image](https://user-images.githubusercontent.com/69865283/197088449-21a6d641-17cf-4941-ac4e-b7a7c181bdcc.png)


![image](https://user-images.githubusercontent.com/69865283/197088560-88f70ff6-2669-4da9-826e-99eee4327c92.png)

# IPSec

IPsec is a group of protocols that are used together to set up [encrypted](https://www.cloudflare.com/learning/ssl/what-is-encryption/) connections between devices. It helps keep data sent over public networks secure. IPsec is often used to set up [VPNs](https://www.cloudflare.com/learning/access-management/what-is-a-vpn/), and it works by encrypting [IP](https://www.cloudflare.com/learning/network-layer/internet-protocol/) packets, along with authenticating the source where the packets come from.

Within the term "IPsec," "IP" stands for "Internet Protocol" and "sec" for "secure." The Internet Protocol is the main routing protocol used on the Internet; it designates where data will go using [IP addresses](https://www.cloudflare.com/learning/dns/glossary/what-is-my-ip-address/). IPsec is secure because it adds encryption* and authentication to this process.

*Encryption is the process of concealing information by mathematically altering data so that it appears random. In simpler terms, encryption is the use of a "secret code" that only authorized parties can interpret.

[IPSec cloudflare article](https://www.cloudflare.com/learning/network-layer/what-is-ipsec/)

# IPSec Datagrams

## Tunnel Mode

In Tunnel mode, everything is encapsulated in the IPsec datagram. So when the data is transmitted across something like the internet, the Layer 3 devices only use the IPsec header to route the packets until they get to their IPsec destination. This is used typically in site‑to‑site VPNs and remote access VPNs. 

## Transport Mode

In transport mode, all of the data is protected by the protocol suite; however, the original IP headers or not. The payload is protected here still, which is very beneficial and is more often used in peer‑to‑peer traffic scenarios, but can be used in others as well. 

![image](https://user-images.githubusercontent.com/69865283/197088093-6c4cb1f1-a5ec-46a7-b8b4-41586d0187c0.png)






