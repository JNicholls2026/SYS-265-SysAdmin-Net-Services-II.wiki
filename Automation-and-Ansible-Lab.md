# Automation with Ansible

**Systems Administration 1 featured a very short introduction to Automation of Linux Administration using Ansible.  We will extend this in Systems Administration 2, to include more advanced topics as well as the inclusion of Windows.  We will control our heterogeneous server environment using Ansible on Ubuntu.**

controller (ubuntu), ansible1(centos) and ansible2(rocky)

## Lab Setup:

### controller (ubuntu)

**Networking Setup**

LAN Network Card:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/663d34a3-158e-4a7b-a41d-12f1a9b723ee)

Netplan Config:

```
cd /etc/netplan
sudo vim 00-installer-config.yaml
```

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c69cd3e6-db0b-4449-bf8d-35ebcd75ebcc)

```
sudo netplan apply
ip a
ip route show
```

**Account Creation:**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/2c5cf4ff-6463-4be9-af68-a8490eaaf687)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/cb84b0fc-7b50-4492-8f06-617de604b107)

**Hostname Config:**

```
sudo vim /etc/hostnme

sudo vim /etc/hosts

sudo vim /etc/cloud/cloud.cfg

sudo systemctl reboot
```

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/a3265257-594e-4e5c-a85a-c9e32a34f093)

### ansible01 (centos)

**Networking Config**
LAN Network Card:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/55e4074d-0471-458d-be8b-c5c306d7b168)

nmtui config:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ce84cd75-1059-490f-bd47-7d3dd8e8700f)

**Hostname Setup**

nmtui:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/640104ae-f9e1-4d4c-8e0e-dead161824c1)

confirmation:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/f9fe1475-40aa-46f7-90c8-40da9e2b315f)

**Account Creation**

```
useradd deployer

usermod -aG wheel deployer

passwd deployer
```
### ansible02 (rocky)

**same as ansible except for the IP and Hostname**

**Deliverable 1.  A screenshot similar to the one below showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/cb1fac3f-dae2-4254-a163-b80e23bdb49f)

**Deliverable 2.  Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.  Provide a screenshot similar to the one below.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c29a8c89-35b4-4562-8067-39941ec97e1e)

### Installing Ansible

```
sudo apt install ansible sshpass python3-paramiko
```

**Deliverable 3.  Provide a screenshot similar to the one below, indicating a successful ansible installation:**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0cb20bd9-4373-4c51-b2d2-09c0904c302f)

### SSH Keys

create sudoers file on all 3 boxes: (I used NANO against my will VIM SUPREMACY)

```
vim /etc/sudoers.d/sys265
```

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0df16d4e-d0f0-4b43-a15f-98b07b2156c4)

I had to install vim on rocky

```
eval $(ssh-agent)

ssh-add -t 14400
```