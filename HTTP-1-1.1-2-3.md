
![image](https://user-images.githubusercontent.com/69865283/208337113-dd5b5c7e-7177-48d7-b7ce-c48c2e7a1957.png)


# HTTP1

Only one request for one connection. If we want to send the second request we need to establish new tcp connection to that server

**Every request to the server requires separate TCP connection**

![image](https://user-images.githubusercontent.com/69865283/208336861-ad779d39-4749-4690-b319-1b0f22aa5861.png)

![image](https://user-images.githubusercontent.com/69865283/208342149-f6a78cb8-c8fb-46ba-b782-398296cbbc59.png)


# HTTP1.1

![image](https://user-images.githubusercontent.com/69865283/208336944-9445c6c1-c474-4db4-8c1a-2ce5c5f0a802.png)

## Pipelining

It also allows the pipelining. Client can send the multiple requests before waiting for each response for that request. The response must be received in the same order as the request. **This is tricky to handle**, so the support for the Pipelining is removed in the many browsers.

![image](https://user-images.githubusercontent.com/69865283/208337014-e7f9f65d-fe8d-40c7-9c19-46d29e730210.png)

## Head-of-line Blocking

The subsequent request of the same connection must wait for the previous request to complete.

![image](https://user-images.githubusercontent.com/69865283/208338158-1093b195-e4ad-43d8-9117-b6a7cb2093fb.png)

# Multiple TCP connection

To keep the loading perfomrance in the acceptable level browsers normally keep multiple TCP connections to the same server and send request in parallel

![image](https://user-images.githubusercontent.com/69865283/208338405-059df350-ce96-457a-8a4d-988abfd9adaf.png)


# HTTP2

![image](https://user-images.githubusercontent.com/69865283/208338570-eb3f2909-7327-43d4-b0ee-41cb58c9d36d.png)

HTTP Streams, where the multiple streams of request could sent to the same server on a single TCP connection. Unlike HTTP1.1 pipelining each stream is independent of each other.(It doesnot need to sent/receive in order). It solves the **Head-of-line Blocking issue** in the Applicatio Layer but still the issue persists in the transport Layer. 

## Push

![image](https://user-images.githubusercontent.com/69865283/208338926-598463aa-5fbc-456a-81c6-aca268db12bd.png)

# HTTP3

The Head-of-line blocking is eliminated in the Transport layer by using the QUIC over UDP.

![image](https://user-images.githubusercontent.com/69865283/208339019-12160878-f6b3-457e-8e05-2b1e3cdcf1a7.png)


**QUIC can easily handle the switch between one network to another. Since it not uses the TCP. It uses UDP and also the connection ID plays important role in the QUIC. So change in the IP address doesn't affect the performance**

Ex: When we switch from WiFi to Cellular connection TCP will be teardown and establish new connection but in the QUIC its not the case.

![image](https://user-images.githubusercontent.com/69865283/208339304-27b64beb-b67e-45b4-bef9-6d622bfba981.png)





