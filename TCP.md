# TCP

Allows two endpoints to exchange data reliably and efficiently over a network even with the packet loss.

![image](https://user-images.githubusercontent.com/69865283/195619742-81a10619-6eb6-4441-be2c-10c671200459.png)

![image](https://user-images.githubusercontent.com/69865283/195619977-5c5b56a2-9229-405b-aa69-b7a8d18d751f.png)

![image](https://user-images.githubusercontent.com/69865283/195636908-fc5b16b9-e3b8-454a-9645-5479389222c6.png)

**Four Tuple**

- Source IP
- Dest IP
- Source Port
- Dest Port

![image](https://user-images.githubusercontent.com/69865283/195637249-944a1965-5b33-4e9b-9c03-8765486e7fd0.png)

# Socket

IP:Port is socket.

![image](https://user-images.githubusercontent.com/69865283/195638677-3f4a3be6-91fb-4fda-9c43-6cb429094663.png)

[Socket](https://www.scaler.com/topics/computer-network/socket-programming/)

# TCP Header

![image](https://user-images.githubusercontent.com/69865283/195749412-985d3a7f-2773-487a-90fa-555b7305b9e6.png)

![image](https://user-images.githubusercontent.com/69865283/195749462-1b68eba3-d169-4413-869f-d2412124c628.png)

![image](https://user-images.githubusercontent.com/69865283/195749505-f0a4a398-3ff7-4f20-9693-15f01a144822.png)

![image](https://user-images.githubusercontent.com/69865283/195749540-33c0feee-5217-4494-aaa1-f5686ce8085e.png)

![image](https://user-images.githubusercontent.com/69865283/195749577-c99b2dd4-cd08-4144-9ef9-92b397610604.png)

![image](https://user-images.githubusercontent.com/69865283/196013468-8c7af91c-ee96-4e9e-9ab3-1b944c78de3b.png)

![image](https://user-images.githubusercontent.com/69865283/196013483-f3e01e6e-3b29-4168-bf23-ae7f433150ae.png)

![image](https://user-images.githubusercontent.com/69865283/196013647-1e23665c-bfb5-47eb-baaa-43542452cd15.png)


**Push flag in the sender side says don't put me in the buffer quickly send me on to the wire. In the receiver side, don't put me in buffer quikly send me to the application**

![image](https://user-images.githubusercontent.com/69865283/196013567-e67ba872-e929-4eb8-b906-bdaac93c2f49.png)

In TCP, packets with the "Reset" (RST or R) flag are sent to abort a connection. Probably the most common reason you are seeing this is that an SYN packet is sent to a closed port.

But RST packets may be sent in other cases to indicate that a connection should be closed. 

![image](https://user-images.githubusercontent.com/69865283/196013697-ea420f85-494c-4a07-b239-c6ce8170b26e.png)

![image](https://user-images.githubusercontent.com/69865283/196013749-136fe38d-594c-45d7-a7b1-bfa15abde370.png)

![image](https://user-images.githubusercontent.com/69865283/196013785-ce9dae51-8740-462c-ad9a-8f018febd1be.png)

![image](https://user-images.githubusercontent.com/69865283/196013853-20787ec0-d5b0-4f3d-98ca-a9d7b3eff792.png)



# Connection State

There are 11 different TCP conenction states. Here is the few

![image](https://user-images.githubusercontent.com/69865283/195637665-2e1cc414-f4b9-4d38-85af-6c57c64558b8.png)

# Handshake

![image](https://user-images.githubusercontent.com/69865283/195741879-54492d59-60b4-43e9-bd1f-41aaa4d7edb8.png)

## iRTT

iRTT - initial round trip time. 

The time delay between the TCP SYN packet and the ACK packet.

![image](https://user-images.githubusercontent.com/69865283/195889015-be1f4beb-93a7-46df-a24a-6c8f5129fc41.png)


Calculated by the wireshark. We can see that when we click on the SYN/ACK packet.

![image](https://user-images.githubusercontent.com/69865283/195750574-bc08bf8c-a5e5-4c6c-8eaa-056a0eb481d5.png)

## ISN

![image](https://user-images.githubusercontent.com/69865283/195742024-17d37521-1d06-4f1b-91e2-43a7e2043e8a.png)

Relative Sequence number is set by the wireshark. Because the client will advertise the server the random sequence number that it will start counting the packets and the server also did the same. But wireshark shows that (raw) and also the relative sequence number that starts from 0. So for us (humans) it will be lot more easier.

![image](https://user-images.githubusercontent.com/69865283/195742169-504d0362-5175-4377-acff-09b3508373e2.png)

## Flags

![image](https://user-images.githubusercontent.com/69865283/195742464-8f9e03dd-c727-4863-9f88-4a53b1febf3f.png)

## Window size

It is TCP receive buffer values. Meaning that the receivercan receive that amount of bytes from the sender without sending the ACK.

![image](https://user-images.githubusercontent.com/69865283/195746658-c3d87b00-4bac-4ee7-bb9b-4b105835684a.png)


![image](https://user-images.githubusercontent.com/69865283/195742582-e57c6c70-a32e-451c-b917-6069ea64da9d.png)

## TCP Options

![image](https://user-images.githubusercontent.com/69865283/195742790-bfc950a9-77fd-4682-bbe5-73fdefe45f2d.png)

## SYN/ACK

![image](https://user-images.githubusercontent.com/69865283/195743050-905d0ef6-bdfa-4072-acaa-c8631eec8a5e.png)

### Window Size



![image](https://user-images.githubusercontent.com/69865283/195743170-acc7c4ee-94cc-4774-9be6-412ce0efdda0.png)


### Server Side Options

![image](https://user-images.githubusercontent.com/69865283/195743252-2838d1f6-de39-412b-886c-ea2ac78bf04a.png)

## Session Termination

Consider Endpoint A and B. 

If A is sends Fin, B responds with ACK and the same happens in other direction B sends Fin, Responds with ACK.

![image](https://user-images.githubusercontent.com/69865283/195995516-75a19ff6-082f-4d27-828f-d7765007192d.png)

**Termination is kind of 4 way handshake.(2 pairs)**. But that can be done in only 2 packets. A sends Fin and B responds with FIN and ACK(ACKing the FIN and also it sends the FIN in the same packet).

![image](https://user-images.githubusercontent.com/69865283/195995726-935e42b0-972e-4462-9dc5-c2de642e7bea.png)



# TCP Window scale

![image](https://user-images.githubusercontent.com/69865283/195744073-db3d016c-3d36-472b-9bf1-75f4d8e0b0ca.png)

![image](https://user-images.githubusercontent.com/69865283/195744448-30c7f67e-dd24-4abf-9408-940acea24d56.png)

![image](https://user-images.githubusercontent.com/69865283/195746114-7d63a09a-c274-4346-ab17-d743fbda2dc5.png)

# MSS

![image](https://user-images.githubusercontent.com/69865283/195744804-5a98f558-6776-48a6-9146-e5289a8742a4.png)

Sometimes the MSS value of the SYN packets can be changed by the intermediate routers(if it is configured to do so). The reason is if the Client sends the MSS value as 1460 and sent it to the wire, it should come across the networks. once it reaches the router it will see the MSS and its MTU if the MSS is greater than the MTU then that router will reduce the MSS to its MTU - 40. The - 40 is for the IP headers and Ethernet headers.. Since MSS is Maximum segement size (TCP segment). The MTU size considers the whole packet size.


![image](https://user-images.githubusercontent.com/69865283/195745393-5620580d-8824-46cf-97b2-2a6ab70cd80d.png)

# ISN

![image](https://user-images.githubusercontent.com/69865283/195852918-22bfc8c1-2933-4915-b8f5-3ffbe430c342.png)

## Sequence number

![image](https://user-images.githubusercontent.com/69865283/195853342-c48662fb-89fc-4af2-b8fe-0c584d134b6c.png)

The Application data transported to the Transport layer. The transport layer then breaks the big chuck of data into pieces according to the **MSS** value they have negotiated.

Lets assume MSS as 1460 bytes

![image](https://user-images.githubusercontent.com/69865283/195854391-0b65d627-42e7-43c4-9b02-e113bb30cc0a.png)

![image](https://user-images.githubusercontent.com/69865283/195854528-242c924b-6d0d-4f8a-8816-17291c25c950.png)

Acks for the received bytes.

**The sequence number is a counter used to keep track of every byte sent outward by a host. 
If a TCP packet contains 1400 bytes of data, then the sequence number will be increased by 1400 after the packet is transmitted.**

_Sequence number - number of bytes sent by the host_


**The acknowledgement number is a counter to keep track of every byte that has been received. If 1000 bytes are received by a host, it increases the acknowledgement number by 1000 when it sends out a packet in response.**

_Acknowledge number - number of bytes received by the host_

[Reference](https://www.ibm.com/docs/en/zos-basic-skills?topic=layer-transmission-control-protocol-tcp)

![image](https://user-images.githubusercontent.com/69865283/195854739-a6da2637-3964-4e76-a003-7f272f742578.png)

![image](https://user-images.githubusercontent.com/69865283/195857942-690bbbf1-4024-4d9b-bed3-cc9563525fd0.png)

# Packet Loss

![image](https://user-images.githubusercontent.com/69865283/195858206-4aade587-eb04-490b-92fb-e39bfa320d19.png)

# Out of Order

![image](https://user-images.githubusercontent.com/69865283/195858522-a8f9a52a-8ed5-4c83-b541-512a285a64c9.png)


# TCP Receive Window

![image](https://user-images.githubusercontent.com/69865283/195863173-ebae3069-5706-4af4-9a0f-57aaff41ba89.png)

The Receive Window size is always been sent in all packets, which is used to say that i have this much amount of bytes in buffer. If the buffer size (receive window size) sent by the endpoint decreases that means the buffer is filling up.

![image](https://user-images.githubusercontent.com/69865283/229556228-eb546e02-f509-43e9-9018-5a500827e475.png)


![image](https://user-images.githubusercontent.com/69865283/195863907-cc54ec27-afc9-4f5f-b500-00e6b54d5b47.png)


![image](https://user-images.githubusercontent.com/69865283/195866601-28319346-3d52-4503-bfd4-4265579fa73b.png)

![image](https://user-images.githubusercontent.com/69865283/195866724-2553b75c-59e2-4252-86bf-56f3a58c29d3.png)

# Zero Window

The client is not processing the data and it will receive the data until the window size is equal to zero.

![image](https://user-images.githubusercontent.com/69865283/195867278-dfe976ee-9b5a-4701-9b18-6fb992cf7f90.png)

**Window size 0 indicates that no more space left to receive data the Server has to stop sending the data.**

After some time either the Client can request the data once it processed the data (got some space in buffer) else the Server can query the client like any update on the window size.

![image](https://user-images.githubusercontent.com/69865283/195867921-b40a4555-6b4f-4ddd-b58e-ecd53f19dd3b.png)

The Window size can actually limits the bandwidth. Even the Server and the network is ready to send the large data if the client has smaller window size then the Server won't send the data.

![image](https://user-images.githubusercontent.com/69865283/195868558-e5a9350e-6156-4847-9401-38deaea8dcde.png)

![image](https://user-images.githubusercontent.com/69865283/195868736-ab9b28a1-b3e0-407d-a13e-75a3f3a51445.png)

![image](https://user-images.githubusercontent.com/69865283/195869075-1c8207c2-113b-43e0-bb6c-4ae3e76c735a.png)


# Bandwidth Delay product

b - bits

B - Bytes

![image](https://user-images.githubusercontent.com/69865283/195869564-f623b0a3-f1d6-4a9b-838a-d715cc86d060.png)

If the TCP window size of the Client is equal to the Bandwidth Delay product then only we could make use of the available Bandwidth.

# Retransmission

## Time based retransmission

*Note: in the below example we have ack for the packet but in the real world its not the case. In real world the ACK is for bytes of data received. For simplicity we mentioned packet.

![image](https://user-images.githubusercontent.com/69865283/195882454-6762c383-fd6d-44b5-9220-a15e647b70e2.png)

## RTO - Retransmission Timeout 

The Transmission control protocol (TCP) retransmission timeout (RTO) is calculated based on a round-trip time (RTT) with weighted smoothing.

**This is the Standard retransmission time in TCP**

![image](https://user-images.githubusercontent.com/69865283/195883382-57450e91-128e-49a7-83d8-1a3757d7647d.png)


# Fast Retransmission by SACK

**SACK (Selection ACK) must be supported for the Fast retransmission**


![image](https://user-images.githubusercontent.com/69865283/195883810-53614ea7-7683-4aad-ae1a-8b33186fbc7f.png)

When an endpoint receives 3 Dup ACKs with SACK (Dup ACK - The ACK number will be the same as the previous packet ACK number but in the TCP options the Seclection ACK will be done with the bytes ranges.) 

The SACK supporting will be negotioted at the time of handshake. 

![image](https://user-images.githubusercontent.com/69865283/195884547-d57647c6-9a55-48e3-8cfa-e4776b7bff89.png)

# Spurious retransmission

Basically “Spurious Retransmission” means that data was sent again that the receiver had already acknowledged but the Sender not got that ACK.

![image](https://user-images.githubusercontent.com/69865283/195884785-4d67c542-41b0-4155-8589-f52f81c0509c.png)


# Duplicate Acknowledgements

![image](https://user-images.githubusercontent.com/69865283/195886693-b0b6802e-d5f5-4ac7-8be2-7e3be83d36a5.png)

## Dup ACK with SACK

There can be the Dup ACK with the SACK to indicate the sender some intermidient seq have been missed(not receiver by the receiver)

![image](https://user-images.githubusercontent.com/69865283/195886953-8fad29ee-e029-4cff-9315-a36d6d633773.png)

**The Dup ACK will be continously sent until the sender sends the missed sequences.**

Possibly,

![image](https://user-images.githubusercontent.com/69865283/195887546-cf8f2b75-8912-4346-b809-f3e9151fba36.png)


# Packet Loss - Cause

![image](https://user-images.githubusercontent.com/69865283/195887844-e5166618-7974-4358-b46d-3518e8013452.png)




