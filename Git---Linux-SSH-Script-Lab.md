# Git and Linux SSH Script Lab

Necessary Git Commands:
```
git add . (adds all new files to the staging area)

git commit (records changes made to files to a local repo)

git push (After commiting, you can run this to send them to your repository)

git pull (updates your local repo to what is in the external repo 
```

**Sensitive information such as passwords, SSH Private Keys are frequently exposed by inattentive repository owners. Anything other than sample, non-production passwords should not be used or documented.  Private keys should also be left out of even private repositories.**
**#SecOps**

## Part 1: GIT

**Install Git on docker01 (Mine was already Installed)**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/5047fbbc-6f1d-42fc-9154-6c4844f0bd44)

**Create The clone**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/184b2af2-c57d-46f8-85bf-bb5bbadff812)

**Create a Directory Structure**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/fa4fa986-c507-4d50-8b8d-19d3b331341a)

**Add, Commit, and Push**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/531ed752-d93d-4676-8b5a-3b77a1e37917)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/fe513300-6bb9-486b-919d-8424fc5ec6c4)

**Deliverable 1.  A screenshot similar to the following that shows the configuration files (not your wiki) added to your github site.  Note how the README.md is displayed**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/9f22698e-c355-436e-a4c0-d839c701656f)

**Git Clone**

Deliverable 2.  Provide a screenshot similar to the one below

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/2e247ed1-a71f-4b2d-9d49-282f24bc2b50)

### Git on Windows

**64-bit version of git on mgmt01**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/5753056a-6e05-4677-831e-3a9053e8ecdc)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/3253aaf1-f2e1-47d6-be62-fe380366a9bc)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/f76b1958-c3af-4db8-8cc1-e0a3886578b8)

**Clone repo on mgmt01**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/cdc5bdc6-27ae-49a8-9ea1-9fe2800abf11)

**Modify Your Repo**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/6aea62c5-77ab-428c-b859-dc4d17fbb6aa)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/68466a85-f186-4888-b476-6b617abd5f69)

**Deliverable 3.  A screenshot similar to the one below**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/bb4e2f5f-f69d-4a23-bd8f-a666ddd530f5)

**Deliverable 4.  Re-commit with the comment, “oops”, and push.  Provide a screenshot similar to the one below.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/c20cfd85-94fb-4f65-a356-84f269af394a)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/2f18b153-a709-4ece-9140-668face55134)

**Deliverable 5.  Provide a screenshot similar to the one below, that shows README.md being pulled.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/5ae779e5-25b5-4136-8dc0-28d65745743a)

## Part 2: Hardening SSH

### Install git on web01

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/8f1e3aff-586c-4659-aeb2-214dcebc3d14)

### Clone your repo on web01

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4fefbe6d-fa2a-41ae-9f7f-09b23c14abb2)

**Deliverable 6.  Provide a screenshot that shows your submitted secure-ssh.sh file**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4273c378-b604-4a52-9497-abcb74a79526)

### Create RSA Key Pair

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4dac79fe-4ffe-414b-bb6e-97ce95164577)

### Copy PUBLIC Key

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/b24fa0d2-e997-428c-aa74-f4a1e6af18bc)

**Deliverable 7. Provide a screenshot similar to the one below that shows your public key on github.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/a3cbd96a-ac70-427a-86a0-c17e3e1fef2d)

### Hardening Script

**Synchronize Repo on docker01**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/6eeab480-420e-459d-92f8-1e411be05c18)

**Deliverable 8.  Provide a screenshot, showing the passwordless login.**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/ac678b5b-ca36-4c57-ada2-4f213b3e4168)

**Deliverable 9.  Cat the script syntax, show a test running of your script on docker01, and the passwordless ssh login from web01 (similar to the one above).**

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4b0e8281-d2cd-4c53-adbf-57eb1c467e4a)

![image](https://github.com/JNicholls2026/SYS-265-SysAdmin-Net-Services-II/assets/114191684/4fd9a0d8-6bdc-4a5b-95bc-0c48a48a874f)
