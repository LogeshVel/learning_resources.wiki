[IPv6 Cheatsheet](https://packetlife.net/media/library/8/IPv6.pdf)

[IPv6 - Scaler Topics](https://www.scaler.com/topics/ipv6-header-format/)

[IPv6 – notes](https://lostintransit.se/2010/12/08/ipv6-notes/)

[IPv6 Basic Packet Header](https://www.juniper.net/documentation/en_US/junos/topics/concept/ipv6-flow-basic-header-oveview.html)

[IPv6 Packet Format](http://www2.ic.uff.br/~michael/kr1999/4-network/4_07-IPv6.htm)


![image](https://user-images.githubusercontent.com/69865283/196033221-fea77d58-559a-4405-9b6d-0e177a8dce40.png)

![image](https://user-images.githubusercontent.com/69865283/196033320-219147fe-95ec-42b9-a652-f0402701c185.png)

![image](https://user-images.githubusercontent.com/69865283/205796216-e0b31735-3755-4242-a9be-33ef78840731.png)


# Hexadecimal

For octal we need 3 bits to represent.

For Hexadecimal we need 4 bits to represent. (Each hexadecimal digit has four digits of information)

![image](https://user-images.githubusercontent.com/69865283/205491072-33cccf12-69dc-4f7e-8d11-55c754580371.png)

![image](https://user-images.githubusercontent.com/69865283/205491089-ef1ba0c9-83a4-4d36-87cd-ce3508097253.png)

# Why IPv6?

![image](https://user-images.githubusercontent.com/69865283/205491371-6340f600-a48e-4c12-9f67-3628c6a29123.png)

![image](https://user-images.githubusercontent.com/69865283/205491409-6c1b92bb-d4bf-4b7a-a2ec-22af4a861f7d.png)

# IPv6

![image](https://user-images.githubusercontent.com/69865283/205492686-4bed8c0b-7296-46b3-8ca4-260af96a6bf4.png)

![image](https://user-images.githubusercontent.com/69865283/205492759-c3cad501-cd47-4a54-aec0-a1c851f86aa5.png)

![image](https://user-images.githubusercontent.com/69865283/205499961-d02d640e-b6f5-42c6-8385-7806d2c712d5.png)

![image](https://user-images.githubusercontent.com/69865283/205668199-3a152a36-6276-4eec-a0d3-ad8662873daa.png)

## Packet Format

![image](https://user-images.githubusercontent.com/69865283/196033397-cbcfeab6-2c7c-419e-8a70-f82982cf0e07.png)

![image](https://user-images.githubusercontent.com/69865283/205670660-4c5aa8b6-b862-4205-a9fb-ba93a50abf39.png)

![image](https://user-images.githubusercontent.com/69865283/205670958-4d8e5ff1-3ad7-4015-8aff-d9910c801119.png)

![image](https://user-images.githubusercontent.com/69865283/205671080-4d5fb441-e01d-4da7-9bc0-a157f52958ec.png)

![image](https://user-images.githubusercontent.com/69865283/205802212-acab657c-9c65-4d31-8996-610241a71b02.png)


[ietf](https://www.ietf.org/rfc/rfc3697.txt)


![image](https://user-images.githubusercontent.com/69865283/205800500-85f18136-23c0-47ad-84f2-48bb333cb621.png)

![image](https://user-images.githubusercontent.com/69865283/205800619-7c8a8ffc-44a1-4781-8517-1a4e222b2de3.png)

![image](https://user-images.githubusercontent.com/69865283/205800700-2ee56047-1ec8-4a41-a78d-57fc0e6ffaa9.png)


![image](https://user-images.githubusercontent.com/69865283/205671222-2448d105-e13d-47b9-8b7e-6d1391ecdb23.png)

![image](https://user-images.githubusercontent.com/69865283/205671321-c560a897-2c1e-4d72-9e53-673b5efcc269.png)

![image](https://user-images.githubusercontent.com/69865283/205671387-86f0d8ab-ba2a-459f-8056-e41ab146831d.png)




## Prefix

![image](https://user-images.githubusercontent.com/69865283/205500093-2eaa4d17-5159-43da-a93d-8f08f344044e.png)

![image](https://user-images.githubusercontent.com/69865283/205500177-77fb1c4e-b55d-4a09-9ed5-d62052c05d7f.png)

If the prefix is the multiple of 4 then its easy to calculate the network address and the host address.

But what if the prefix is not multiple of 4. Then we need to go for the binary calculation.

![image](https://user-images.githubusercontent.com/69865283/205500297-831bd67c-47e3-4b40-8dd3-1361595300f6.png)

## EUI

EUI is used to make the IPv6 host portion that will be attached to the provided IPv6 Prefix.

**EUI is a method of anutomatically generating IPv6 address using a specific prefix and a MAC address**

![image](https://user-images.githubusercontent.com/69865283/205500946-ef16ee85-d1ff-4ba0-8168-eaac98fd119a.png)


![image](https://user-images.githubusercontent.com/69865283/205501187-dd86f2e6-ae64-4a8b-9199-cf9f1c233558.png)

## IPv6 Address types

### Global Unicast address

![image](https://user-images.githubusercontent.com/69865283/205501751-3779a4bc-c927-442b-aa84-47f7d58b1f9e.png)

### Unique Local address

![image](https://user-images.githubusercontent.com/69865283/205661784-2ce8bd86-839d-4d86-8736-d2d36bbd3bda.png)

### Link Local address

![image](https://user-images.githubusercontent.com/69865283/205662194-aef7311e-7400-4150-b200-bfd6c608afa2.png)

### Multicast address

![image](https://user-images.githubusercontent.com/69865283/205663075-4e6072c5-157b-4b12-929a-5ea66ba1db13.png)

![image](https://user-images.githubusercontent.com/69865283/205663263-81a19d16-0f61-4301-aac4-8413bcbd17e9.png)

### Anycast

![image](https://user-images.githubusercontent.com/69865283/205664504-7cecdd87-7317-4a74-93fc-7d8063f6917f.png)


### Loopback address

![image](https://user-images.githubusercontent.com/69865283/205664650-e45aaf16-4e6d-423e-93f7-52229078a5ab.png)

# Pcap

![image](https://user-images.githubusercontent.com/69865283/196033429-251412b3-2a2b-4e78-bef6-66d0eec2e15b.png)

# Solicited-Node Multicast Address

![image](https://user-images.githubusercontent.com/69865283/205792101-51d2538f-1e83-4daf-a9bf-6843c98a9726.png)

![image](https://user-images.githubusercontent.com/69865283/205792243-c33f1386-3c5f-43ee-a0c3-9a88371ed8c8.png)

# Neighbor Discovery Protocol - NDP

[ICMPv6 NDP messages](https://github.com/LogeshVel/learning_resources/wiki/ICMP#icmpv6)

![image](https://user-images.githubusercontent.com/69865283/205792551-e792e8b2-6f0d-4e56-bcb4-cafc89d1918c.png)

## Neighbor Solicitation - NS

![image](https://user-images.githubusercontent.com/69865283/205792817-a021428d-4479-4535-bf3e-35419746616c.png)

*In the Destination MAC it uses the Multicast MAC for the NS. Since IPv6 has no broadcast so NS uses the Multicast MAC address.

## Neighbor Advertisement - NA

![image](https://user-images.githubusercontent.com/69865283/205793288-7fd488a5-8c15-4577-b5d7-645bc90729e4.png)


### IPv6 Neighbor Table

![image](https://user-images.githubusercontent.com/69865283/205793490-7c5e2a78-cabb-4eea-ad3a-36ceec35863e.png)

## RS and RA

![image](https://user-images.githubusercontent.com/69865283/205793789-c99d6f06-f723-4b9b-b0eb-d6c2483dc00a.png)


# SLAAC

![image](https://user-images.githubusercontent.com/69865283/205794135-a760c744-5a8f-4655-91f1-7febd86fa04c.png)


# Duplicate Address Detection - DAD

![image](https://user-images.githubusercontent.com/69865283/205794369-47bbb7bc-baf3-4491-937a-58968203a343.png)











