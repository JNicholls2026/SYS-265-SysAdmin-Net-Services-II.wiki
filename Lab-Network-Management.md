### Configuring web01-james

Net Config:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/6102db36-3db9-48e5-bcee-3aca5c6be80c)

Hostname Change:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/f9595726-b186-4216-8a8a-7dced1045c46)

DNS Records:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/143d998c-8ad5-4ca2-95ec-501b4fb9eedf)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/515826b7-e3fc-456e-997e-5f23104530ba)

### Configuring SNMP

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/53ceda9c-27f1-4f07-8cfa-a12e8d1f97e9)

Enabling Service in pfsense:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/e4df7c36-2d95-4a7c-ac9e-a4d9973fc386)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/15819a80-2fb4-4a41-86ab-d21749d46770)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/27780962-20ef-454e-ab85-e4f21b5146b0)

Restart SNMP:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/d10c7fa6-505e-4a23-8f10-ebf53ff0efcd)

### Configure nmon01-james

Net config:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/3bf874c5-9b20-4824-9509-0b70dbbe7e8e)

Hostname:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/2997568a-acd2-4306-b221-fa1cabd976e5)

SSH:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/34ffe5dc-ecaf-4aac-8e12-0e28137b7d3d)

### Install SNMP Client

Installing SNMP:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/9e0485dc-e216-425c-af12-1825fcb6c5bd)

Deliverable 1.  Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname):

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/b2b1bc77-7e7d-4622-9503-54ffe93b08e2)


### Installing and Configuring SNMPD

SSH web01-james:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/75f1dce5-27fc-4166-9033-e7fc431b9bca)

Installing SNMP Server:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/fd1313bc-40a8-49b9-b7e1-a8cdba9940d5)

Configuring SNMPD.conf:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/d34d648b-258b-4d45-8a9a-ec344c78d077)

Backup Location:

I created a backups directory located at /etc/backups

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/80107427-12e0-4897-94bf-075db35c627f)

Enabling port 161/UDP:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/39e565ec-9e3d-4b41-bc32-666dbb717e67)

SNMPD Status:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/8c4841ba-3808-45b8-8ea0-16513b509cca)
