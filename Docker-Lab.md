### Networking Setup

Frequently Used Docker Commands:

```
docker ps - displays all running docker containers

docker run - creates running containers from images to run commands inside
```
Setting up LAN Adapter:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/d2d67176-2b96-4633-b2c9-065eff10adf5)

Netplan Setup:

Configuring the networking in ubuntu is annoying but not too bad once your used to it, it is alot like nmtui with it all being typed out

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0cc71ec8-6502-4ed4-9843-0c231a27e222)

Hostname Change:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/5c6b3fa9-db66-4883-8a0c-1c49c01daf00)

New Sudo User:

I had to use adduser command rather than the useradd we have been using, it works in ubuntu but causes issues

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/801963d5-63f5-4bd4-b094-118eb562c23c)

DNS Config:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/1b1acc6b-89a6-4562-9667-dcc5d3483a5c)

**Deliverable 1.  Screenshot showing PuTTY or PowerShell SSH session from mgmt01 (use hostname, not IP address).  Elevate to root using sudo -i and within the session, ping champlain.edu.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/affef9b3-72c4-492b-a8ad-6e7f114b897a)

### Install Docker

Update:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/33c2b136-a591-49ac-8dff-4198916afb21)

Install:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/fca44997-72c0-44b1-ad41-cf4ce941bf5c)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0be82398-a109-4a5c-a912-e3112cf7e13a)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/d614d64b-b6ee-4ea5-86e8-9d18d488787f)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/7fa71459-6ff7-4e15-84f0-37e3867f3881)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/9d6966cd-5ce1-413c-af0a-94e833fc3c12)

**Deliverable 2.  Confirm the Docker Service is running and provide a screenshot below:**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4295b7e0-2a05-480a-93de-00547318da6e)

**Deliverable 3.  Confirm that your sudo user can access and print out version information using a screenshot below**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/dcd0b3af-837b-4279-8f45-d855d489c4bd)

### Docker Hello-World

**Deliverable 4.  After running the docker hello world application as your named user & providing a screenshot below, explain what has happened?** 

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/55a73268-d9d1-442c-abe3-5a1d9058879f)

### Install Docker-Compose

Step 1:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c052d185-cf24-499a-8ce9-803dbf70d8a0)

Step 2/3:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/51e7678b-7098-44ef-959d-0e4a7765671e)

**Deliverable 5.  Provide a screenshot similar to the one below that shows the docker-compose version.(Same as above screenshot)**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/e3733dda-9233-4521-b17a-c5a6cab9434f)

### Hello Message

**Deliverable 6.  Provide a screenshot similar to the one below showing your "Hello Message":**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0b043e10-93dc-47cd-bdf3-533722071657)

Docker Images:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0a9fb8ca-1330-42f9-8382-a182aa0f3c31)

### Docker Arch Linux Container
The following commands will:
   1. Print out the current version of Ubuntu on docker01.

   2. Print out the current version of docker01's Linux kernel.

   3. Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.

   4. Print out the kernel being used by the Ubuntu container.

**Deliverable 7.  Provide a screenshot below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/512a61a4-4e3b-4bcd-8dba-e9b77b731064)

### Docker Web Application

Docker Run Command:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/78547357-01fc-49b3-9920-15eddb4fa906)

**Deliverable 8.  Research the docker run command.  What does the -d and -P mean?**

-d means to detatch, it allows the container to run in the background without taking up the terminal

-P means to publish, it allows you to publish all exposed ports on host interfaces

### Docker Networking

**Deliverable 9.  Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ee3baae7-31aa-4896-a829-00f4be3919ed)

Stopping the Test App:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/49c78707-d43f-4918-b294-45bbdf3fee5c)

### Dockerized Wordpress

docker-compose.yml:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/085e537f-d4ad-4236-8ee4-d69987b6d9c0)


docker-compose up -d:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/abb31d2e-e0dd-4429-9034-12276199aa0b)

SUCCESS:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/61e83358-ac85-4412-a19f-d49497a6ff42)

**Deliverable 10.  Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/035d1475-a11a-4883-8cdb-e98c8e9af0eb)
