# Problem Solved by SACK

When the SACK is not supported by either the Client or Server the SACK feature is not used throughout the Connection.

The Problem that the SACK resolves is that when the Client sends as stream of data (Transport layer is responsible for splitting up the larger chunk of data to MSS value) and if any of the intermediate bytes lost then the Server will send the ACK a byte before the lost bytes.. even though it receives the next set of bytes it is not able to ACK them since SACK is not suppported.

![image](https://user-images.githubusercontent.com/69865283/195962860-10f39af4-4bc8-4943-9ff4-0eb453ddb5cb.png)

Since the Server doesn't sent the ACK for 3 set of bytes even though it received the last 2 set of bytes. The client will wait for the retransmission to be triggered.

![image](https://user-images.githubusercontent.com/69865283/195962902-fe537983-8f85-4a6f-8b4d-2e1eb27ad056.png)


![image](https://user-images.githubusercontent.com/69865283/195962913-2bb84444-69ed-4675-91bb-b4a0e0bbcb3a.png)

## if SACK is supported

SACK acknowledges the all the data before the point of loss and all the data after the point of loss.

![image](https://user-images.githubusercontent.com/69865283/195962977-98a04e65-b454-48fd-9eed-251680eeaf8c.png)

**SACK is done by the duplicate ACKs. Because the ACK number will be the Seq number that is before any point of loss. And the last two set of bytes (after the point of loss) is ACK by SACK meaning the ACK number will be the same Seq number of data before the point of loss but in the TCP options we could see the SACK ranges for the Seq number the Server received.**


![image](https://user-images.githubusercontent.com/69865283/195963068-d90b2081-9856-4a1e-af7b-74645399bb4c.png)


![image](https://user-images.githubusercontent.com/69865283/195963148-4ca49ed5-586a-47ff-8674-c79e5b6f4033.png)


# DSACK

![image](https://user-images.githubusercontent.com/69865283/195963275-e71f2b35-aa69-4a06-92b6-e967d9f56561.png)

![image](https://user-images.githubusercontent.com/69865283/195963281-093553af-e37a-40ca-b6ec-ed7fc1a11132.png)

![image](https://user-images.githubusercontent.com/69865283/195963297-d64131da-dd25-4a88-ab20-4812ce18220e.png)

This SACK makes that data to be fast retransmitted... Since the packet is delaying but not lost

![image](https://user-images.githubusercontent.com/69865283/195963321-b467da36-155f-4962-8b95-b15bec3683d0.png)


![image](https://user-images.githubusercontent.com/69865283/195963861-fb98c68d-fcd9-4257-b2fc-20aaa021c5ee.png)

![image](https://user-images.githubusercontent.com/69865283/195963913-f66c9d87-8abe-4bc2-99dd-1de18deddbf4.png)

# Congestion Control

[Reference](https://www.educative.io/answers/what-is-congestion-control-in-tcp)

![image](https://user-images.githubusercontent.com/69865283/195964471-c5d1b02d-125a-45eb-8b00-6129dec77a5f.png)

![image](https://user-images.githubusercontent.com/69865283/195964506-51a3e089-5aa3-4013-9bfb-cc02a2e0a453.png)


![image](https://user-images.githubusercontent.com/69865283/195964512-646ba565-b12e-4e51-953f-d24fb13bfbd2.png)

The Endpoints that uses TCP were smart but not the Network

![image](https://user-images.githubusercontent.com/69865283/195964541-7d534d74-a5d3-4c15-b8d3-c587239930b4.png)

## Core Components
There are lots of Congestion control algorithms out there.

### Initial window

At first the sender will send the 2 full size MSS packet and waits for the receiver to ACK that. Once the reciever ACks then it starts sending the data

The Number of packets that put into the wire initially that depends on the Congestion control algorithm

![image](https://user-images.githubusercontent.com/69865283/195965187-1f99d435-572d-4bba-b1db-bcd786247b14.png)

### Slow Start

After the intial data transfer, the sender then doubles the packet count that have sent in the initial window and waits for the acks and then doubles the packets and so on...

![image](https://user-images.githubusercontent.com/69865283/195965240-206a1fe0-9df9-4a17-ae92-9965dc9eb7af.png)

*cwnd - Congestion Window

Note: The Congestion Window size is never put into the wire. We can't find whats the value of the Congestion window.

![image](https://user-images.githubusercontent.com/69865283/195965375-bc33763c-b9f5-45a3-bd4b-618db987f1e4.png)


*ssthresh - Slow Start Threshold.

Once the Slow Start threshold is met the Congestion window mechanism is changed from Slow Start to the Congestion Avoidance.

### Congestion Avoidance

In the Congestion Avoidance state the packects stops doubling (seen in slow start) and increments one packet each time it got success ACKs

![image](https://user-images.githubusercontent.com/69865283/195965447-c4dd5652-aa45-4f2f-9607-0003f4c678eb.png)

### Timeout (Packet Loss)

We send the packet but we haven't received the response

When the Congestion algorithm detects the packet loss it just halves the current size, moves to the Slow start and then sets new Slow start threshold and then again moves to the Congestion Avoidance state gradually.

![image](https://user-images.githubusercontent.com/69865283/195965544-f39b6c2e-ae27-4395-8aed-9dee897e5c0e.png)

**The Congestion window size will be halfed even for one packet loss.. so this is not the efficient way to handle the scenario so comes the _Fast Recovery_**


### Fast Recovery

In the Fast recovery instead of backing off to half of the current size of the congestion window, it  will be backed off to little lower size(not halfed can be 1/4th kindoff) 

Again from there it will start the Slow Start and then move the Congestion Avoidance state..

![image](https://user-images.githubusercontent.com/69865283/195965711-0c947d3f-ce2f-4d8d-9700-2d486d8e6f0d.png)

## Flavors of Congestion Algorithms

**All these values, initial window size, slow start threshold, backoff size all depends on the flavor of TCP used**

![image](https://user-images.githubusercontent.com/69865283/195966141-9e956cf4-4d59-4e08-969d-848750cd6b3b.png)

![image](https://user-images.githubusercontent.com/69865283/195966289-4f798b12-852f-4d8e-9319-fd00aa9c0340.png)


*LFN - Long Fat networks (High bandwidth and High latency - 10Gbps,150ms)
CTCP - Compund TCP


## Receive Window

The Sender is limited to send the data not beyond the receive window

![image](https://user-images.githubusercontent.com/69865283/195964581-8b503d90-6387-45d3-bfd9-8126eb626de5.png)


![image](https://user-images.githubusercontent.com/69865283/195964878-e0886217-29c2-45c6-be3a-156a994b879f.png)

Eventhough the recieve window is at its max (1GB) the sender will decide how much data should i send. 

Its depends on the the congestion window or the receive window value which is smaller then thats the max data in flight.


Also the max data in flight is depends on the Bandwidth Delay Product(BDP)

## Receive window VS Congestion Control

![image](https://user-images.githubusercontent.com/69865283/195964984-3d053c62-daaf-433a-9a9f-c8a52579252b.png)

# Congestion Detection

## Packet Loss

When it saws the packet loss then it sticks with the previous congestion window size where it get the success ACKs

![image](https://user-images.githubusercontent.com/69865283/195966320-718c6db0-22f2-40bd-a15f-c88587c8be37.png)

## Latency

The sender will calculate the latency and tries to adjust the congestion window based on that to avoid the congestion.

![image](https://user-images.githubusercontent.com/69865283/195966362-a7fd9d1e-77de-4a6b-817e-5ca6742572e0.png)

# Measuring Bytes in Flight

Since the COngestion window size is not advertised we need to calculate that. We could calculate that successfuly only when the packet capture is done at the sender side.

![image](https://user-images.githubusercontent.com/69865283/195966453-f5627c28-fa5b-4089-bf98-5e0b9f25ad62.png)

![image](https://user-images.githubusercontent.com/69865283/195966494-5a5b8113-ba76-482b-8bbb-aaaa1afa22d1.png)


In the Below image u could see the maximum receiver window size of the receiver is 212992. So the Sender will not have the congestion window greater than this or the bytes in flight won't be greater than this.

![image](https://user-images.githubusercontent.com/69865283/195972585-d8d25df1-5fe2-4bf3-a0dc-db614914ab06.png)

From the below image u could see that the slow start happens after the congestion window collapse.

Sender sends some data waits for ACK, then increases the size and waits for ACK.......

![image](https://user-images.githubusercontent.com/69865283/195972672-44af5d3c-789f-4b8c-87ba-8c415c5d2b28.png)


Below is the throughput graph which is used to see how the Congestion window build and rebuilds

Statistics -> TCP Stream Graphs -> Throughput

![image](https://user-images.githubusercontent.com/69865283/195972901-58c8fc62-1620-476a-9f0b-261521965057.png)

# TCP Analysis feature - Wireshark

![image](https://user-images.githubusercontent.com/69865283/195987578-de1f99bc-0c35-46f8-a2e6-8f6cf97e9495.png)

**Whenever in the Wireshark packet if we see [] then it is calculted by the Wireshark**

![image](https://user-images.githubusercontent.com/69865283/195987652-07f10be0-084b-418c-b960-d39cb90340d3.png)

# TCP Window update

Here in the image, packet number 229 and 232 is same except the TCP window size. The Ack number is same for the both packets.

![image](https://user-images.githubusercontent.com/69865283/195988639-7057ecca-3913-4091-95d9-b6d370449c7c.png)




