# Layer 2

## Class of Service - COS

- 3 bit value (8 possible values, 0 - 7)

But 6 and 7 are reserved.

In Layer 2 we have 2 encapsulation technique

- .1q (Dot1Q is an IEEE's open standard)

- ISL (**Inter-Switch Link** is cisco proprietary)

![image](https://user-images.githubusercontent.com/69865283/205079672-8516f1f3-a4a3-4f1f-bdf9-581508104384.png)

# Layer 3

## Type of Service - TOS

![image](https://user-images.githubusercontent.com/69865283/205079935-415e996d-a19a-4c5d-86f3-696be6d94ab0.png)


We have

- IP Precedence (which is three bits)

- DSCP (Differentiated Servie Field Code Points, which takes 6 bits out of 8 leaving 6 and 7 for reserved)

2^6 = 64

The IETF pre-selected 21 Values from the 64 possible values and gave them names.

**The name is PHB - Per Hop Behaviors**

![image](https://user-images.githubusercontent.com/69865283/205424676-c6379740-0950-414b-89a7-c82d3a1a521c.png)

![image](https://user-images.githubusercontent.com/69865283/205424782-e46e83e7-db42-4da7-a5b0-dae6ab1d35c9.png)


AF**d**d - the first digit is the DSCP equivalent IP Precedence.

Ex:

AF21 - if this marking is intercepted by the Router that supports only IP Precedence then it will consider this as a IP Precedence 2.

This is mainly for the Backward compatibility. So the DSCP values can make sense if that is intercepted by the router that only speaks IP Precedence.

### ECN in IPv4

![image](https://user-images.githubusercontent.com/69865283/205085191-6a027227-bec4-4a97-99ae-5856288a5a3e.png)

# RED 

![image](https://user-images.githubusercontent.com/69865283/205431017-daee3649-68a3-4ee4-b754-a2b07dd332bf.png)

![image](https://user-images.githubusercontent.com/69865283/205431101-6a9ede69-9be0-4ed7-a4f2-e150cdf8008c.png)

![image](https://user-images.githubusercontent.com/69865283/205431195-478da4ad-d4ff-4bc9-b535-96a12b5afd9b.png)


[RED and WRED](https://www.juniper.net/documentation/en_US/junose15.1/topics/concept/qos-red-wred.html)

[WRED](https://www.cisco.com/c/en/us/td/docs/ios/qos/configuration/guide/12_2sr/qos_12_2sr_book/congestion_avoidance.html)


# Shaping and Policing

![image](https://user-images.githubusercontent.com/69865283/205431420-30e43733-a9e4-48a0-acfa-c4c65ba2f03f.png)








