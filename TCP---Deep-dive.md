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







