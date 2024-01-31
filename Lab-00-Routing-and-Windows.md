Our goal is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.

## **Step 1: Configure all adapters:**

fw01:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/494722d2-144f-4851-8947-5ac5605d911f)

ad01:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/1d48c614-e936-4f82-b24a-ec711e804ffe)

mgmt01:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c7275fc7-7116-45f4-85ea-f7975dc83a5f)

nmon01:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4dbb42a1-624a-4974-b2a1-ed65133769dd)

web01:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/586f8d43-3167-4b12-a3a6-0b9779aad69f)

wks01:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/9723d4ff-a0cd-4ea3-b4fd-11dbcd93c6b6)

## Configure the firewall

### Configure Interfaces on fw01:

My WAN IP is 10.0.17.118/24 (Your WAN IP will be different)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/9f477f03-983a-4246-aea6-0223cef0afe0)

### Configure Static Networking and Local Admin on wks01

Local Admin Account:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/74757f96-93b1-458d-a730-01aabdb41355)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/22b0b6df-f018-41ad-b609-ef73abcdccea)

Temporary Network Config:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/a2410e0c-9d88-463e-805f-920f661d309e)


Successful Navigation to pfsense website:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/9e7afdcd-25a7-401b-a279-749b11d4a1b5)

### Configure the firewall in the browser

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/69e6f368-60c2-447e-a837-9fd5d960c756)

### Configure Active Directory

Hostname:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c2c6b604-e6fa-4883-894f-b7286185f628)

Network Config:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/67569b20-4e9e-4b0e-9fba-ac48a50c1ea7)

Installing Active Directory:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/3525ca88-376b-46c0-8ea1-a6f87ba72854)

Installing Forest:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/7dc1f813-8cb4-4b72-b177-5ee457bc1d56)

Domain:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ba8bde60-7e4a-4ad9-bc79-ae157375f76c)

### Configuring mgmt01-james

Network Config:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/7ebdd547-0801-4143-b084-02fa6a900c47)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/18d41ce7-9565-4870-935e-d1a45e3e70d5)

Install Features:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4328856e-e666-4c0f-bb9a-7044cdc8a131)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/87f7c6dc-6eab-48dc-a94b-9fa668d63181)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/e044ddf5-bc8f-48af-8bba-80f1c8f69ac8)

Creating Domain Admin:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/eb1c1865-d259-4595-98cf-ed564fb4a8af)

(Successfully created but disabled because of password error)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/80badb28-f89a-44a8-b547-05d7b6252cb0)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/2268d7fc-afea-4ec6-b57f-37f0a150c71a)

Add Server:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/fcbb0ba9-9434-4bdf-8e13-e0390326c172)

### Creating Domain Users

james.nicholls-adm:

This account was already created completely minimally to join the ad server to mgmt but now I can fully configure it

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ccec8809-72a9-42c2-add3-74026756df94)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/32db98be-581d-46aa-8a9d-308c939ba5de)

james.nicholls:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/87297fd2-0628-442c-925b-b0d025e56756)

### Setting Up DNS

Reverse Lookup Zone:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/06cf4893-6ade-44de-8218-4da76a8cc0e8)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ea5d16f0-e6de-4e5b-b553-ce63ddab8222)

Lookup Zones:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c53718e8-8103-4425-80f7-48a6248d6c08)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/dbef5a51-7620-4097-bcae-037f45eb7405)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/979c0ad2-cf1f-4345-aa6f-8d126e724661)

### Domain Changes

Joining wks01 to Domain:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/fc1e929a-d410-442c-9663-b87ee956cd29)

### Deliverable 1:  Invoke powershell on mgmt01 and query the active directory for your three Windows computers:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/abce55d4-bb71-4c9b-ae5f-8de713e51628)

### Deliverable 2:  Enumerate your two named Domain Users (adjust filter for your name)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/145148f8-4ab2-4eb9-ad95-f46e1047ad4d)

### Deliverable 3:  Print your DNS Server address and DNS A Records.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c99ba38b-8ca8-43a4-b19b-7c25dd7e3769)

### Deliverable 4:  Check the first 3 hops of your route.  Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network.  You can use the powershell or the traditional tracert method.  Provide a screenshot.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/cfa5b79a-af92-45b0-b348-6d0b35d31886)

### Deliverable 5:  Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and output ptr records.  Here's what the output should look like:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/a3af481f-1bd2-49ed-856f-b89e46cb2c92)

### Deliverable 6:  Tech Journal - This is similar to last term. This week’s journal should include a course journal page for SYS265 that has an initial entry, and include your notes from your environment configuration (in far more detail than the example). Make sure you include a list of at least 3 terms or topics from the lecture or lab that you want to learn more about, and your research results. Be sure to add your instructor’s GitHub account as a collaborator if your wiki is not public. 
