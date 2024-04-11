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

```
ansible --version
```

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0cb20bd9-4373-4c51-b2d2-09c0904c302f)

### SSH Keys

create sudoers file on all 3 boxes: (I used NANO against my will VIM SUPREMACY)

```
vim /etc/sudoers.d/sys265
```

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0df16d4e-d0f0-4b43-a15f-98b07b2156c4)

I had to install vim on rocky

As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.

**KeyGen:**
```
eval $(ssh-agent)

ssh-add -t 14400
```

**ssh-copy-id:**
```
ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@10.0.5.91

ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@10.0.5.91
```

Successful SSH without password:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/d4636a70-94d5-4143-88a2-b4a4f3e1012e)

**Deliverable 4.  Demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller.  Provide a screenshot similar to the one below that shows passwordless authentication and then passwordless elevation to root on each system.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/d21a5e29-d56d-4752-a23e-f56318cccafc)

### First run

Setup the following directory hierarchy and inventory file on controller-yourname.  The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS.  Run the first ansible ping. 

I ran into issues echoing into inventory.txt so I sudo -i into root and then ran it again while writing the absolute path since I was now a different user

```
pwd (should return /home/deployer)

mkdir -p ansible/roles

cd ansible/

echo ansible01-james >> inventory.txt

echo ansible02-james >> inventory.txt

cat inventory.txt (Quality Assurance)

ansible all -m ping -i inventory.txt
```

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/72bad1ba-c464-40e9-a1ff-2bf8621c64ca)

Try a few ad-hoc operating system commands similar to the use of id below

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/78dd5fc0-932d-4797-83f2-a0d629e6b93e)

**Deliverable 5.  Provide a screenshot of one of your executed commands (not id)**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/8d0277f8-3082-4ae7-bd51-8ac6ad2a4d39)

Update your inventory to categorize your ansible2 host by type.  Then test ping against just the hosts under the [webmin] tag

```
ansible webmin -m ping -i inventory.txt
```

### webmin playbook installation

```
ansible-galaxy install semuadmin.webmin -p roles/

ls roles/
```

### Login to webmin as root@ansible02-james

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/74eba20f-4c44-4760-a6dc-79f64e732856)
