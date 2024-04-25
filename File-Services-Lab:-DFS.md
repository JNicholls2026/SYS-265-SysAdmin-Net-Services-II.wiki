# File Services Lab: DFS

## Prerequisites

There are two new Server Core 2019 VMs in your environment. So, you know what that means: provision them, joined to the AD Domain, and managed via MGMT01. You may pick your own available LAN-based IP addresses for these systems, from .25 down. And as always, parse through the lab thoroughly. 

dfs01-james 10.0.5.24

dfs02-james 10.0.5.25

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/bbe09c68-fa96-416b-95a3-38232f04bbb1)

### File Server Role

Make sure to install the file server role on both DFS1 and DFS2.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/528aebc9-5574-4d68-8b80-578dc54c6e6d)

### Create 2 shared folders

Via Computer Management on DFS1, create a new Share named ‘dfs1’ with a folder path of C:\dfs1 which allows Domain Admins full access & others read-only access.

Error Recieved:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/f8f35130-50c0-4ac9-a88c-4904b908ce2c)

Great Guide For This Issue:

https://www.wintips.org/fix-computer-cannot-be-connected-you-must-enable-com-network-access-in-windows-firewall/#method-2

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/12fb2390-0227-4fa1-bf4d-640b011f9245)

**Deliverable 1. Screenshot showing WKS01 accessing two new shares and files as above alternatively you can show GUI screenshots.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/5715aecf-7f27-4fc6-bc9b-1de3415bddf8)

### Install DFS

Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01. 

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/2d3dd7c6-28c6-4f4c-9efb-67fbe97d4197)

Add the two server roles DFS Namespace and DFS Replication for file and storage services on MGMT01. 

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/6998aba0-e01f-4e8f-82d2-ee5f37d0040c)


Add DFS Replication server role to both DFS1 and DFS2. Open the DFS Management Console under file & storage services on MGMT01.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/de34a133-6be7-4abe-8b6f-2dd48752e62e)

### Configure DFS Namespace

Create a new DFS Namespace on MGMT01, making it a namespace server.

Name the namespace “dfsshare”, editing the share permissions to allow all users read & write to a local path of C:\DFSRoots\dfshare for a domain-based namespace. See screenshot below.

Select a domain-based namespace to create. When finished, your domain-based DFS Namespace should look like below:

**Deliverable 2. Screenshot showing your domain-based DFS namespace with MGMT01 as a nameserver.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ab3e92fa-a1c4-4185-81c5-9f4b8f80b5ae)

### Creating a folder in the DFS Namespace

Create a new folder in your DFS Namespace called “SYS265”, and add Folder Targets from DFS1 and DFS2.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/bcc5ce54-3a8c-4b33-9e3a-cdc1a3b5af1d)

Yes, you will want to create a replication group to sync the folder targets.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/db9fe735-d898-4be9-9076-d347a23e32e1)

Which then prompts to create a Replicate Folder for DFS Replication:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c6c7206b-5a9c-4fe9-830a-39a47b64b77e)

Make certain to add both DFS1 & DFS2 to the DFS Replication Group:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ee549396-92bb-4b81-8a3c-578afd490b99)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/423b507a-c71e-495a-a5e2-50c6d372cb1a)

Full Mesh with default settings to connect all DFS parties involved.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0f94c36f-79c8-4b9a-8264-6427144ff678)

All things in life should be green with checkmarks:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/0ff55323-bed5-4a56-906d-49703f8af78f)

Back on WKS01, you should be able to access the test file three ways: DFS1’s share, DFS2’s share, and via the new SYS265 DFS share:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/2b565d8b-caee-4474-8c3b-5b7b920b221e)

Create dfs-share1.txt on \\your name.local\dfs share\SYS265

**Deliverable 3. Screenshot of WKS01 showing creation and access to dfs-share1.txt using three shared paths: DFS1’s share, DFS2’s share, and via the new DFS share.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/39587d7c-38a9-4fc4-98f1-88bb0830b18a)

### Time to Break Things

Disable the network adapter in DFS1. Then on WKS01, attempt to access the same 3 shares through file explorer or powershell:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/520f7eae-1d1f-4970-a828-03e81d7b8065)

**Deliverable 4. Screenshot showing DFS1 down while DFS2’s share and the DFS share available.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/1ee93af6-526a-48d7-8521-621c1022dcb8)

**Deliverable 5.  a) Explain briefly why DFS1’s local share is down and DFS2’s share & the DFS share are online? b) Also briefly explain why when the dfs share is initially assessed that only one of your test files appears?**

A:

The purpose of having 2 DFS Boxes is to set up redundancy so when one box goes down. We configured them with the role "replication group" which means that each share replicates the others content creating redundancy.

B:

This is because dfs01 was set up to be the primary member meaning it takes priority in replicating files. Since the df01.txt file was on dfs02 it was overruled by the replication of the contents of df01. This allows for synching to be made easier but won't be good for merging documents from multiple shares.

### Conduct the following tests.

**Deliverable 6.  Provide a screenshot that illustrates this test**

With DFS1 still down, add a file to \\dfs2\dfs2 called dfs2-test2.txt

Re-run the ls test above on both \\dfs2\dfs2 and on \\yourname.local\dfsshare\sys265

Reconnect DFS1 and do the ls test on \\dfs1\dfs1

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/695d2d02-9bc4-4f5c-ba56-61894b9a6786)

New File Didn't Appear Immediately but did appear

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/f3dcec02-b6b4-4558-812d-221b53646004)
