[Wireshark Filters](https://youtu.be/-MLkdg4s4ew)


# Membership filter

```
ip.addr == 8.8.8.8 or ip.addr == 9.9.9.9

ip.addr in {8.8.8.8, 9.9.9.9}
```


![image](https://user-images.githubusercontent.com/69865283/194735320-2edaf146-c84b-45ea-bfd4-2ac49c64fcd6.png)

is equals to

![image](https://user-images.githubusercontent.com/69865283/194735344-e1141bcc-a944-43c7-8078-2e2f3025cacc.png)

![image](https://user-images.githubusercontent.com/69865283/194735595-f3e0fc28-5ed5-4547-8097-12d356929a38.png)

**Range in membership**

Ex: if we need the packets that has the tcp ports from 47640 to 47650 (47640-47650)

```
tcp.port in {47640..47650}
```

![image](https://user-images.githubusercontent.com/69865283/194735676-c0b6115e-ef86-4a03-8ba2-2f2c85c19638.png)

# contains

contains is case sensitive

![image](https://user-images.githubusercontent.com/69865283/194736016-0b392c51-a306-4809-82b5-0ba2f8eba37d.png)


# matches

macthes is case insensitive

![image](https://user-images.githubusercontent.com/69865283/194736219-c5a16211-bf15-4013-bc74-d89b32ac64dd.png)



Packets that contains the string .org or .com


So here they haven't specified any particular protocols to look for example they haven't asked about tcp or udp or something. So we started from the ethernet frame itself.

![image](https://user-images.githubusercontent.com/69865283/194736542-d2b777e3-87b9-43fe-bce6-c0dac12c387c.png)



