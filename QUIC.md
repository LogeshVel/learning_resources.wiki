The Connection request and the TLS Client hello are happend in the same packet.

The ACk for the connection request and the TLC Server hello is in the response packet for the request


**Only in the initial converstion (1 request, 2 ACK, 3 client ACk) the headers of the QUIC is clear text after that the all the packets of the QUIC is encrypted**

![image](https://user-images.githubusercontent.com/69865283/196078599-5e42f746-84ba-4317-8503-f30734243c50.png)


![image](https://user-images.githubusercontent.com/69865283/196075986-e2a6a49b-9a78-4271-a031-cd7a709abd97.png)



![image](https://user-images.githubusercontent.com/69865283/196075027-8e803657-6d76-4d34-91a0-062d787e5431.png)

![image](https://user-images.githubusercontent.com/69865283/196075295-9f42228f-b8e0-422e-a112-f7fd2afb43de.png)

![image](https://user-images.githubusercontent.com/69865283/196075316-e3684551-cc72-41ca-80d8-023724ff24ea.png)

![image](https://user-images.githubusercontent.com/69865283/196075585-65e53d19-e947-4729-a7f4-ab4769d36cd9.png)

# TCP Roundtrips

![image](https://user-images.githubusercontent.com/69865283/196075722-6f6e7b34-9ff9-4195-a6f7-1febe877f3d3.png)

# QUIC Roundtrips

![image](https://user-images.githubusercontent.com/69865283/196075801-be0857ea-b553-4cab-a107-8f81f07c5209.png)

# Header Security

## TCP Headers are clear text

![image](https://user-images.githubusercontent.com/69865283/196075925-7843b186-5ca1-41b8-b417-5b5a2a106950.png)


# Protocol Stack

## Standard TCP Web

![image](https://user-images.githubusercontent.com/69865283/196076227-101f9d63-8e87-4593-b5aa-a37c27d118f5.png)

## QUIC stack

![image](https://user-images.githubusercontent.com/69865283/196076364-2c0b06a3-446c-44c7-ac80-1ccacf76131c.png)

![image](https://user-images.githubusercontent.com/69865283/196076402-bc5dd06c-9b3d-4b8b-b852-225bf2b62adf.png)

# HTTP/3 over QUIC

## Cons of HTTP2

![image](https://user-images.githubusercontent.com/69865283/196076802-17f21c48-418f-4769-b166-0b074b0994e9.png)

## QUIC

![image](https://user-images.githubusercontent.com/69865283/196076967-d7b05c84-6015-4018-9a90-769041a07327.png)

# PCAP

![image](https://user-images.githubusercontent.com/69865283/196077343-d35fe859-a32e-4274-8a56-9a243e226d4a.png)

## TLS is inside QUIC

![image](https://user-images.githubusercontent.com/69865283/196077524-b0279b02-1e7f-4e19-8969-00bb680234d8.png)






