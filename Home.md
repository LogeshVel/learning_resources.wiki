# Networking

![image](https://user-images.githubusercontent.com/69865283/196082856-38f2a14a-8780-4962-90c1-ed9afa5a8c3c.png)

![image](https://user-images.githubusercontent.com/69865283/205446834-ee873184-f756-4b89-8cf4-735124afa979.png)

---

# Header sizes

Ethernet headers are typically 14 bytes (Destination/Source MAC + Type) or 18 bytes with VLAN tags, while the IP header size varies: IPv4 is 20 bytes (minimum) to 60 bytes (with options), and IPv6 has a fixed 40-byte header, simplifying routing by removing variable fields like IHL and checksums, relying on extension headers instead. [[1](https://notes.shichao.io/tcpv1/ch5/), [2](https://www.sciencedirect.com/topics/computer-science/internet-header-length), [3](https://networklessons.com/switching/introduction-to-ethernet), [4](https://www.reddit.com/r/ccna/comments/cii59e/ethernet_frame_header_size/#:~:text=Some%20pictures%20(for%20example%20inside%20the%20ICND1,type'%20fields%20omitting%20the%20preamble%20and%20sfd.)]  

### Ethernet Header 

• Standard Ethernet Header: 14 bytes (Destination MAC (6) + Source MAC (6) + Type (2)). 

• With VLAN Tag (802.1Q): Adds 4 bytes, making the header 18 bytes. 

• Note: The Preamble (7 bytes) and Start Frame Delimiter (SFD, 1 byte) are part of physical layer framing, not usually counted in the header size for MTU purposes. [[3](https://networklessons.com/switching/introduction-to-ethernet), [4](https://www.reddit.com/r/ccna/comments/cii59e/ethernet_frame_header_size/#:~:text=Some%20pictures%20(for%20example%20inside%20the%20ICND1,type'%20fields%20omitting%20the%20preamble%20and%20sfd.), [5](https://docs.starlingx.io/planning/openstack/the-ethernet-mtu.html), [6](https://www.sciencedirect.com/topics/computer-science/ethernet-header#:~:text=1%20The%20static%20length%20of%20the%20Ethernet,next%20protocol%2C%20such%20as%20Internet%20Protocol%20(IP).)]  

### IPv4 Header 

• Minimum Size: 20 bytes (no options). 

• Maximum Size: 60 bytes (with options, in 4-byte increments). 

• Key Fields: Includes Internet Header Length (IHL) to define variable length, Header Checksum, Fragmentation fields. [[1](https://notes.shichao.io/tcpv1/ch5/), [7](https://www.oreilly.com/library/view/ipv6-essentials/0596001258/ch02.html)]  

### IPv6 Header 

• Fixed Size: 40 bytes. 

• Key Changes from IPv4: No IHL, no Header Checksum, no Fragmentation fields (handled by source via extension headers), Flow Label introduced, Hop Limit (instead of TTL), Next Header (instead of Protocol). [[2](https://www.sciencedirect.com/topics/computer-science/internet-header-length), [8](https://www.youtube.com/watch?v=6coV6Pz0M6s#:~:text=IPv6%20header%20format%20is%20of%2040%20bytes,of%20the%20IPv6%20Frame%20Format%20are%20explained.)]


## Fundamentals

* [Practical Networking uTube](https://youtube.com/playlist?list=PLIFyRwBY_4bRLmKfP1KnZA6rZbRHtxmXi)

## ACL

* [Practical Networking uTube](https://youtube.com/playlist?list=PLIFyRwBY_4bRkAk_BkWL3ea6lRvOn8AKs)

# Short Forms

ALPN - Application Layer Protocol Negotiation

