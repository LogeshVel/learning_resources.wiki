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

# IPSec protocol suite

![image](https://user-images.githubusercontent.com/69865283/197089763-5a2302dd-247e-43c3-856c-1e3680d35de3.png)

## AH and ESP

![image](https://user-images.githubusercontent.com/69865283/197090253-3972f96c-abdc-4497-a522-b79de0c241be.png)


###  AH Transport and Tunnel

![image](https://user-images.githubusercontent.com/69865283/197090481-e94a9bc5-91f2-4736-b773-86e9c0e0a9cf.png)

**AH Header**

![image](https://user-images.githubusercontent.com/69865283/197090558-b3a05f12-b973-4c07-bc2e-d0109824ef14.png)

### ESP Transport and Tunnel

![image](https://user-images.githubusercontent.com/69865283/197091210-e5a36c4a-4144-4da1-b1b4-130458452550.png)

**ESP Header**

![image](https://user-images.githubusercontent.com/69865283/197091247-999ce8f3-672d-40b7-a327-d635f92314ec.png)


##  Security Association - SA

![image](https://user-images.githubusercontent.com/69865283/197091365-ca274e54-c145-458d-aeef-767e2d482e9b.png)

# Key Management

![image](https://user-images.githubusercontent.com/69865283/197091480-d11baa08-3ff9-4c81-a865-c9f3dfd72a10.png)

# Cryptographic Algorithms

![image](https://user-images.githubusercontent.com/69865283/197091657-ecd352e4-83ac-4800-84d5-52fbbebb39cc.png)

# IPSec Components

![image](https://user-images.githubusercontent.com/69865283/197091997-3294897c-1454-489c-a491-9e80a63eebcd.png)

![image](https://user-images.githubusercontent.com/69865283/197092023-1dc84b22-41df-4ce2-ab99-7f03368e527c.png)










