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