# AD Group Policy & SW Deployment

## Objectives:

* Setup GPO

* Deploy Application

### Prepare an OU, user & workstation

Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), let’s set the AD stage to deploy a software package. Via AD Users & Computers, create a “Test OU”

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c74d6d1b-501d-4aeb-8d6d-ebc47a5f78ec)

For some fun … use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.

**Deliverable 1.  Screenshot showing only your Powershell commands & output on AD01 via MGMT01:**

Create Software Deploy OU:

```
New-OrganizationalUnit -Name "Software Deploy"
```

Move Objects into New OU:

```
Move-ADObject -Identity "CN=wks01-james,CN=Computers,DC=james,DC=local -TargetPath "OU=Software Deploy,DC=james,DC=local"

Move-ADObject -Identity "CN=james nicholls,CN=Users,DC=james,DC=local" -TargetPath "OU=Software Deploy,DC=james,DC=local"
```

Delete Test OU

```
Get-ADOrganizationalUnit -Identity 'OU=Test OU,DC=james,DC=local' | Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru | Remove-ADOrganizationalUnit -Confirm:$false
```

### Deploying Software via GPO

One popular GPO feature is deploying software across an AD domain.

On MGMT01, download the current Putty x64-bit Windows Installer Package.

Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.

Creating OU Share:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/530c7f5d-e0bd-4630-8d06-9b4ec2620ea4)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/08b48c20-cbcc-41b6-a008-4311e3d94a7d)

**Deliverable 2.  Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it, as below:**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ace3a227-7075-4c48-882e-1a6770acc984)

Via Group Policy Management feature on MGMT (You may need to install this), create a new GPO named ‘Deploy SW’ within the Software Deploy OU.

Install GPM:

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/1f888968-8ea4-4f6c-b3b2-bf3f3a4441d8)

Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/eceaaa64-2d20-40a8-a5bc-97842c06f852)


![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/af4af980-418a-4815-88aa-391c54179ee1)

A completed assigned package should look like below. Then close the GPO Management Editor.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/d43698de-19e0-4106-8d6f-933bd26cd266)

With the new GPO setting, run “gpupdate /force” on WKS01, and then allow the restart when prompted. As always, read the message MS provides to understand why.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c7654224-bf3f-42fd-99ce-80fbf40c2b4e)

Log on WKS01 under your regular named account, and voila ... your new GPO installed Putty.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/355f8665-9c2d-4d9f-9147-95720b156106)

Deliverable 3:  

One screenshot of Event Viewer using the GUI displaying the only single System information event log from the source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4e9c231a-3f7e-40b1-8cef-8b1f6b7a1101)

One screenshot of Powershell displaying the only single System information event log from source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.

```
Get-EventLog -LogName System -After 4/23 | Where-Object { $_.InstanceId -eq 302 }
```

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/30dfa6ca-7a5f-4b98-8455-9896bade363a)
