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

**Deliverable 6.  Provide a screenshot that shows some aspect of Webmin's logged-in interface like the one shown below:**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/74eba20f-4c44-4760-a6dc-79f64e732856)

### Ansible Galaxy

Head over to galaxy.ansible.com and spend some time looking for roles that are built for CentOS, Redhat or EL version 7.


```
ansible-galaxy role install mauromedda.ansible_role_git
```

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/afe8ae87-3cb3-485a-af71-2aa4c2f4b24f)

**Deliverable 7:  Deploy a different role to ansible1.  Provide a screenshot of your successful playbook execution**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/f7f2a750-0b85-4e5a-8be0-1061565ae59c)

**Deliverable 8:  Provide a screenshot of your new service functionality from a remote client perspective.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/fef52e78-ed86-460b-b4d5-15e911c870c6)

### Windows Automation

In Systems Administration 1, we explored the basics of Linux automation with Ansible. We will now see how Windows Administration can be achieved using the same framework.

### Preparing MGMT01 for Ansible

If for some reason, OpenSSH is not installed, one would install it in the following manner from an administrative powershell prompt: (Wasn't Installed for me)

The lab guide is outdated, download from here:

https://github.com/PowerShell/Win32-OpenSSH/releases

Successful Install:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/2fcf7890-a0af-4c03-bba2-eeb9733143ef)

Set Startup to Automatic:

```
&sc.exe config sshd start= auto

&sc.exe config ssh-agent start= auto
```

start ssh:

```
&sc.exe start sshd

&sc.exe start ssh-agent
```

Open Port 22:

```
netsh advfirewall firewall add rule name="Open Port 22" dir=in action=allow protocol=TCP localport=22
```

### Set Powershell to be the Default Shell for SSH

```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

### SSH into MGMT01

**Deliverable 9.  Provide a screenshot that shows a successful ssh login to a powershell prompt from controller to mgmt01 similar to the one below.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/23f5a6bd-708b-4167-b65b-bf0a6b45aa2c)

Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group.  Also include the variables associated with that group [windows:vars].

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/bda1e55d-e150-430c-ba79-187616cbf4ef)

**Deliverable 10.  Provide a screenshot similar to the one below that shows a successful win_ping from controller to mgmt01.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/5ecd9459-6ff2-4c6d-9c31-9a4aaee6abf8)

Add wks1 to your inventory under the windows category and rerun the win_ping.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/09cd4971-421f-4b21-a09b-b40a9de12c78)

**Deliverable 11.  Rerun the playbook with successful pings on wks1 and mgmt1 similar to the one below**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/19428cd4-7a41-4135-a9e6-fc1041717f5d)

### Software deployment using win_chocolatey

Construct a new playbook within the roles directory called windows_software.yml.  This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role.  The list of tasks below will use a module called [win_chocolatey](https://chocolatey.org/) which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

.yml file:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0e8bc5d5-17ca-4e82-80af-38811e264f1a)

Installing Chocolatey Manually:

```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

### Files from Lab

https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/tree/main/AnsibleLab
