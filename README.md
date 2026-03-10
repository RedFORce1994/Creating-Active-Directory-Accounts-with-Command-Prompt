<h1>Lab : Creating Help Desk Accounts in Active Directory Using Command Prompt</h1>

This part of my home lab documentation illustrates how to create a dedicated **Help Desk account** in **Active Directory (AD)** and manage it through **command-line tools (CMD)**. This task emphasizes the practical steps necessary for provisioning accounts for IT support staff, ensuring appropriate permissions and configurations, and automating the process to enhance account management efficiency. Furthermore, this project centers on the administrative responsibilities that a Help Desk account may undertake, including password resets and modifications to user accounts.

<h2>Goals</h2>

- Establish a dedicated **Help Desk account** within Active Directory.
- Utilize **CMD commands** to confirm the creation and setup of the account.
- Allocate suitable **permissions** to the Help Desk account for carrying out administrative duties.
- Activate the **Recycle Bin** via the Active Directory Administrative Center to improve account recovery procedures.

<h2>Documentation</h2>

In this home lab, we will establish a Help Desk account that has the necessary permissions for performing administrative tasks via Active Directory. Additionally, we will activate specific features within our Active Directory settings and utilize certain CMD commands to automate and confirm the creation and configuration of the account.

Prior to setting up the Help Desk account, we should first enable the Recycle Bin to allow for the restoration of deleted items if required. To accomplish this, type "Active Directory Administrative Center" into the search bar located at the bottom left and open it.



1.
<p align="center">
<img width="760" height="678" alt="VZ17SwF" src="https://github.com/user-attachments/assets/b2f5f043-72ed-46fa-8f67-bb73ece28b2d" />
<br />
<br />

In the Active Directory Administrative Center, choose "RedForce.com (local)," and then select "Enable Recycle Bin." Click "OK" to confirm and activate the Recycle Bin feature.

2.
<p align="center">
<img width="749" height="520" alt="pQt6BX4" src="https://github.com/user-attachments/assets/e071d2be-4072-4c14-b661-e6e2004414c3" />
<br />
<br />

After activating the Recycle Bin, the "Enable Recycle Bin" option will appear grayed out, and you will now observe "Deleted Objects" listed under your local domain in the Active Directory Administrative Center. This serves as confirmation that the Recycle Bin feature has been successfully activated.

3.
<p align="center">
<img width="880" height="588" alt="d8reQHG" src="https://github.com/user-attachments/assets/751122e3-8763-4e7a-8f41-b81acf0e1721" />
<br />
<br />

Now, let us access Server Manager by searching for it in the search bar located at the bottom left.

4.
<p align="center">
<img width="759" height="678" alt="8DGUjTj" src="https://github.com/user-attachments/assets/70a5a3fd-22e4-4d76-9874-2928c07d0f09" />
<br />
<br />

5.
<p align="center">
<img width="888" height="727" alt="MkZazor" src="https://github.com/user-attachments/assets/4526f20d-d682-46cd-ba2f-cc0a3d189ce2" />
<br />
<br />




6.
<p align="center">
<img width="325" height="184" alt="qIZjqIS" src="https://github.com/user-attachments/assets/386eaaf3-2829-4984-9b8d-483f7dd12d67" />
<br />
<br />

To begin, launch "Active Directory Users and Computers," navigate to the top menu and click on "View," then choose "Advanced Features" to activate the advanced options within the interface.

7.
<p align="center">
<img width="749" height="527" alt="yu1BCBy" src="https://github.com/user-attachments/assets/ee0e3e8d-6e44-4625-9054-c0a8fd961f68" />
<br />
<br />

In the domain of "RedForce.com," navigate to "Users," then perform a right-click on the "Administrator" account and select "Copy." This action will duplicate the relevant permissions from the Administrator account to the newly created Help Desk account, thereby guaranteeing it possesses the required administrative permissions for its tasks.

8.
<p align="center">
<img width="750" height="528" alt="D0ncvkm" src="https://github.com/user-attachments/assets/ed6e4bba-cd6e-4271-bae3-1a3a7b4f9008" />
<br />
<br />

For the new Help Desk account, please use "Helpdesk" for both the first name and last name, and also set the User logon name to "Helpdesk". This approach will ensure consistency and clarity for the account.

9.
<p align="center">
<img width="675" height="520" alt="hGdpgRr" src="https://github.com/user-attachments/assets/8e7643be-d379-43b6-b5d4-0383aa17e296" />
<br />
<br />

Create a password for our helpdesk account. Then select “finish”.

10.
<p align="center">
<img width="682" height="526" alt="lsiZAtw" src="https://github.com/user-attachments/assets/c3c0b342-6a64-4fca-9995-d4fb62e6d241" />
<br />
<br />



11.
<p align="center">
<img width="751" height="529" alt="o2Xzxh9" src="https://github.com/user-attachments/assets/23d91b77-dd43-4222-a7a5-850b8f84d19a" />
<br />
<br />

It is now evident that our Helpdesk account belongs to the same groups as our Administrator account.

12.
<p align="center">
<img width="817" height="549" alt="b3Glsyv" src="https://github.com/user-attachments/assets/8894370e-3130-43bd-922a-ae8c7d6c7efc" />
<br />
<br />

Now, let us concentrate on essential CMD commands for administrators and the helpdesk. To begin, access the Command Prompt by typing "Command Prompt" in the search bar located at the bottom left and choosing it from the displayed results.

13.
<p align="center">
<img width="760" height="677" alt="6yqyXhC" src="https://github.com/user-attachments/assets/7a377287-d02c-4bf0-a894-05dc9a375ccc" />
<br />
<br />

To execute the initial command, please type "ipconfig" and hit Enter. This command will reveal information regarding your computer's network configuration, which includes your IPv4 address, subnet mask, and additional network setup details.

14.
<p align="center">
<img width="996" height="582" alt="fcVYnMm" src="https://github.com/user-attachments/assets/c2eb403c-0d60-4d61-8d4b-34aa92784497" />
<br />
<br />

We can also enter "ipconfig /all," which will reveal the complete network configuration of our computer. This command displays all network adapters, our settings, and supplementary information that is not presented by the standard ipconfig command, including details such as the DHCP server, whether DHCP is enabled, Lease Obtained, and Lease Expires.


15.
<p align="center">
<img width="994" height="544" alt="ldfDx5P" src="https://github.com/user-attachments/assets/b428cf1e-4639-4fec-82a9-a41d5bc3228d" />
<br />
<br />

Another valuable command is net use. This command facilitates the management, connection, and disconnection of network resources, including printers, shared disks, and various other devices. While we currently do not have any resources mapped, it will enable us to observe existing connections to shared resources or assign shared network resources to a drive letter.

16.
<p align="center">
<img width="1022" height="170" alt="ZvMJPNG" src="https://github.com/user-attachments/assets/004a538e-e242-44c8-b950-75dbaa3e65e1" />
<br />
<br />

The subsequent command is net user helpdesk /domain. This command offers extensive information regarding the "helpdesk" user account, encompassing group memberships, password limitations, and login settings. It is particularly beneficial for managing domain user accounts on a machine that is integrated into a domain, enabling you to examine attributes and configurations pertinent to the specified account.

17.
<p align="center">
<img width="996" height="502" alt="P3MP5VP" src="https://github.com/user-attachments/assets/35030cca-1f72-4a40-bf47-f56bf99f88b9" />
<br />
<br />

Congratulations! We have successfully established the Helpdesk account utilizing Active Directory Users and Computers and performed vital command-line operations that are essential in a Helpdesk setting. Excellent job!

