RSSI - 0dBm is very good, -90 dBm is weak(poor)

# 802.11 frame

![image](https://user-images.githubusercontent.com/69865283/201254116-d99baa99-6dcf-40d4-9644-3ab3995eceb0.png)

**DS - Distribution System/Station (AP)**

![image](https://user-images.githubusercontent.com/69865283/201255241-30084167-0fd3-435c-8778-e203ca2f7944.png)

[MRNCCIEW](https://mrncciew.com/2014/09/28/cwap-mac-headeraddresses/)

![image](https://user-images.githubusercontent.com/69865283/201255841-14c6a0d5-ff6e-441d-b769-53949b343bea.png)


[Aruba 802.11 MAC Header](https://blogs.arubanetworks.com/industries/802-11-mac-header-breakdown/)

# Distributed Coordinate function

![image](https://user-images.githubusercontent.com/69865283/201257596-f82bfe32-c0c3-4d1a-93f9-94e30d913efa.png)

![image](https://user-images.githubusercontent.com/69865283/201257832-00399f8d-cf3b-4641-9c8f-aba629a4ab9a.png)

# CCA

![image](https://user-images.githubusercontent.com/69865283/201257853-f60a0829-43b7-4277-89e3-77a299491bd2.png)


![image](https://user-images.githubusercontent.com/69865283/201257886-1f274773-3cc2-4b4e-805c-8164d2a51aa5.png)

![image](https://user-images.githubusercontent.com/69865283/201258026-2e0c4600-948c-4e68-8ff5-64d587d06f83.png)

[CSMA-CD/CA](https://www.cbtnuggets.com/blog/technology/networking/csma-ca-vs-csma-cd-whats-the-difference)

![image](https://user-images.githubusercontent.com/69865283/201258320-d5589f4c-a9a4-4d0f-b998-155a3a757703.png)


# Frame types

![image](https://user-images.githubusercontent.com/69865283/201351680-058b90ab-39de-4a38-89e9-988a7580ecbb.png)

## Management Frames

![image](https://user-images.githubusercontent.com/69865283/201351836-535154ec-fc12-42f4-ae24-fe8e532169db.png)

**Reassociation means associated to the same SSID but with the different BSSID**

![image](https://user-images.githubusercontent.com/69865283/201352216-5848627e-1c36-4bed-8477-49f22242c084.png)

## Control Frames

![image](https://user-images.githubusercontent.com/69865283/201352400-4750f45b-9bc8-47bf-8b10-745b667daf56.png)

![image](https://user-images.githubusercontent.com/69865283/201352558-86339cb0-0e82-4e6a-aa5f-3dbe6b98ea52.png)


# Client scanning

![image](https://user-images.githubusercontent.com/69865283/201352738-8c612b73-e9d5-49a7-8e4c-d7d9429fa321.png)


# AP States

![image](https://user-images.githubusercontent.com/69865283/201355673-b757b37e-9bcc-44cc-9603-cf6642964b2b.png)

![image](https://user-images.githubusercontent.com/69865283/201355778-0f8485db-0075-43ec-ab34-804fc0edc253.png)

## WLC Discovery methods

Either of this 3 methods is used

![image](https://user-images.githubusercontent.com/69865283/201356012-ab98b080-7254-4c60-80ee-7f641a8e68fd.png)

![image](https://user-images.githubusercontent.com/69865283/201356120-922cf8e0-3b9c-411b-9f79-c0b8ab47b71d.png)

![image](https://user-images.githubusercontent.com/69865283/201356372-94e65b9f-2a67-4b0a-a8de-06d3e4a7fcf0.png)

During that broadcast process of sending out the discovery requests and the responses from the WLCs, those responses will include a load amount, and an access point will attempt to connect to the one that is least loaded. If the access points run into a situation where the wireless LAN controllers are overloaded and there's no more room on any of them there is a procedure to resolve this, and that's priority. Access points can be provided a priority. All access points receive a default of low priority, and you can, of course, go into an access point manually and change that to something else. So maybe you want to provide a high priority to all of your access points along the hallway, but leave it as a low priority for those in the lobby. Something like that. A wireless LAN controller will bump and disconnect a low‑priority access point to favor a higher‑priority access point that has come online.

![image](https://user-images.githubusercontent.com/69865283/201356716-7b4340b9-5c5f-45c9-a04d-9faaba3a96ea.png)

# RRM

![image](https://user-images.githubusercontent.com/69865283/201368791-ac07ecba-23ae-462e-849b-521ab1bb0391.png)

## TPC

![image](https://user-images.githubusercontent.com/69865283/201369036-c862e219-5cce-4f39-92b6-b61d97c84533.png)

## DCA

![image](https://user-images.githubusercontent.com/69865283/201369261-d7cb72c3-d4a3-411d-a02d-70de17b1149a.png)

## CHD

![image](https://user-images.githubusercontent.com/69865283/201369613-dc64184d-4a8a-4ede-8784-117392f5dfba.png)


