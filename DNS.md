
![image](https://user-images.githubusercontent.com/69865283/196069959-82fc13e7-4bc1-47e5-85ab-d04db08ab26d.png)

![image](https://user-images.githubusercontent.com/69865283/196069974-7b718d8d-82de-4739-8bb2-9dbf52975bf5.png)


![image](https://user-images.githubusercontent.com/69865283/196069929-532c12a4-3391-4a09-9cef-5dff2a50bbaf.png)


![image](https://user-images.githubusercontent.com/69865283/196069880-bcd79454-7d71-403d-9815-f773d7986da9.png)

# DNS Query

![image](https://user-images.githubusercontent.com/69865283/196070459-5e90342d-ba8f-4398-9e75-82aac6d31114.png)

# DNS Response

![image](https://user-images.githubusercontent.com/69865283/196070708-c05003b1-bc66-4707-aa34-cfc73cc0d9ff.png)


# Type A record

The "A" stands for "address" and this is the most fundamental type of [DNS](https://www.cloudflare.com/learning/dns/what-is-dns/) record: it indicates the [IP address](https://www.cloudflare.com/learning/dns/glossary/what-is-my-ip-address/) of a given [domain](https://www.cloudflare.com/learning/dns/glossary/what-is-a-domain-name/). For example, if you pull the DNS records of cloudflare.com, the A record currently returns an IP address of: 104.17.210.9.

A records only hold IPv4 addresses.

![image](https://user-images.githubusercontent.com/69865283/196071035-2025e3a6-5585-422c-ae9d-44251246da5c.png)


# Type AAAA 

DNS AAAA records match a domain name to an IPv6 address.

![image](https://user-images.githubusercontent.com/69865283/196070899-8e8ab365-1ea2-4cff-9d06-48f6fe57e651.png)


# CNAME

The ‘canonical name’ (CNAME) record is used in lieu of an [A record](https://www.cloudflare.com/learning/dns/dns-records/dns-a-record/), when a [domain](https://www.cloudflare.com/learning/dns/glossary/what-is-a-domain-name/) or subdomain is an alias of another domain. All CNAME records must point to a domain, never to an [IP address](https://www.cloudflare.com/learning/dns/glossary/what-is-my-ip-address/).


For example, suppose blog.example.com has a CNAME record with a value of ‘example.com’ (without the ‘blog’). This means when a [DNS](https://www.cloudflare.com/learning/dns/what-is-dns/) server hits the [DNS records](https://www.cloudflare.com/learning/dns/dns-records/) for blog.example.com, it actually triggers another DNS lookup to example.com, returning example.com’s IP address via its A record. In this case we would say that example.com is the canonical name (or true name) of blog.example.com.

Oftentimes, when sites have subdomains such as blog.example.com or shop.example.com, those subdomains will have CNAME records that point to a root domain (example.com). This way if the IP address of the host changes, only the DNS A record for the root domain needs to be updated and all the CNAME records will follow along with whatever changes are made to the root.


![image](https://user-images.githubusercontent.com/69865283/196071220-ed4b2f4b-9739-4d49-8f75-5d6c1372e6b1.png)




