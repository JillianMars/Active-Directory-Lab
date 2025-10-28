## 🧰 Tools Used
- Windows Server 2019
- Active Directory Users and Computers (ADUC)
- Group Policy Management Console (GPMC)
- Virtual Sandbox Environment
# Active-Directory-Lab
Hands-on Active Directory lab in a Windows Server sandbox environment. Includes user creation, OU management, and Group Policy setup.
# Active Directory Administration — Hands-On Sandbox

## Overview
This project walks through my experience working inside a virtual **Active Directory environment** using the Pluralsight sandbox.  
I used this lab to practice the tasks that IT support and Help Desk techs do daily. Managing users, creating OUs, and exploring Group Policy settings in Windows Server.

**Environment Details:**
- Domain Controller (DC01)  
- File Server (FS01)  
- Client Machine (CLIENT01)  
- Domain: globomantics.co  

---

## Below are screenshots from my step-by-step setup inside the lab.

### 1️⃣ Administrative Tools on the Domain Controller
![Administrative Tools](AD1.png)  
Started by opening the **Administrative Tools** folder on DC01.  
This is where tools like *Active Directory Users and Computers* and *Group Policy Management* live.  
It’s basically the control center for managing users, computers, and policies in a Windows Server setup.

---

### 2️⃣ Viewing the Domain in ADUC
![AD Domain View](AD2.png)  
Opened **Active Directory Users and Computers (ADUC)** to look at the domain structure.  
Here you can see `globomantics.co`, which confirms the domain controller is set up and running.  

---

### 3️⃣ Exploring Domain Containers
![AD Containers](AD3_USERS.png)  
Expanded the domain and explored the default containers like *Builtin*, *Computers*, and *Users*.  
This view helps understand how AD organizes objects such as users, groups, and machines.

---

### 4️⃣ Viewing Default Domain Users and Groups
![AD User List](AD4_User list.png)  
Checked out existing security groups (like *Domain Admins* and *Enterprise Admins*).  
These built-in accounts are part of how permissions and roles are controlled across the network.

---

### 5️⃣ Creating a New Organizational Unit (OU)
![Create OU](Organizational Unit1.png)  
Right-clicked the domain and selected **New → Organizational Unit**.  
OUs are used to group users or computers together so you can apply policies just to them, for example, by department.

---

### 6️⃣ Naming the OU
![Naming OU](OU2.png)  
Named the new OU **IT_Department**.  
This helps keep directory objects organized and is a common real-world practice in enterprise AD setups.

---

### 7️⃣ Confirming OU Creation
![OU Verification](OU3.png)  
Verified that the *IT_Department* OU was successfully created under the `globomantics.co` domain.  
This is now a dedicated container that could hold users, groups, and even computers for that department.

---

### 8️⃣ Opening Group Policy Management
![Group Policy](OU4.png)  
Opened the **Group Policy Management Console (GPMC)** and found the new *IT_Department* OU.  
From here, Group Policy Objects (GPOs) can be linked to control what users and devices can do, like restricting settings or enforcing security policies.

---

## What I Practiced
- Navigating and using **Active Directory Users and Computers (ADUC)**  
- Creating and managing **Organizational Units (OUs)**  
- Exploring **Group Policy Management**  
- Understanding **domain structures, roles, and permissions**  
- Managing **user access and configurations** in a Windows Server environment  

---

## Summary
This was a great hands-on way to get comfortable with the tools used in real IT environments.  
Even though it was a sandbox, the process mirrored what you’d do on a real network,logging into a domain controller, creating users, and managing resources through AD and GPOs.

---



**Active Directory Administration Lab — Pluralsight**  
- Practiced domain management in a Windows Server environment using Active Directory Users and Computers (ADUC).  
- Created an Organizational Unit (OU), explored Group Policy Management, and learned how to structure users and permissions across a domain.
