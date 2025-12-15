<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Ticket Lifecycle</h1>
This tutorial outlines how a ticket is created and resolved via osTicket. <br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 11 Pro </b> (24H2)

<h2>Ticket Lifecycle Objectives</h2>

- Create ticket via user
- Configure ticket as admin
- Resolve ticket as an agent


<h2>Ticket Lifecycle</h2>

<h4>Creating Ticket</h4>
<p>
A user or guest goes to http://localhost/osTicket -> Open a New Ticket
</p>
<p>
<img width="980" height="384" alt="Step 1" src="https://github.com/user-attachments/assets/d4a894ca-375b-4e26-8a72-6d36e090779f" />
</p>
<p>
Input user info -> Choose Help Topic -> Input Issue Summary -> Create Ticket
</p>
<p>
<img width="839" height="865" alt="Step 2" src="https://github.com/user-attachments/assets/5c19fa42-9de5-4bd7-85f8-c0dab3c25e01" />
</p>

<br />

<h4>Configuring Ticket as Admin</h4>
<p>
Admin logs in via http://localhost/osTicket/ -> 
</p>
<p>
<img width="907" height="556" alt="Step 3" src="https://github.com/user-attachments/assets/1b157f9c-8152-41e7-9a29-92ab47b87659" />
</p>
<p>
Agent Panel -> Tickets -> Click Online Banking ticket
<p>
<img width="964" height="378" alt="Step 4" src="https://github.com/user-attachments/assets/81c46480-2bc9-4df7-94f8-a06aef91464d" />
</p>
<p>
Priority -> Choose Priority Level (I chose Emergency) -> Input optional update -> Update
<p>
<img width="635" height="240" alt="Step 5" src="https://github.com/user-attachments/assets/0212c841-d065-4aa3-8c05-91639eae6562" />
</p>
<p>
Assigned To -> Choose person to assign ticket to (I chose Online Banking Team) -> Input optional update -> Update
<p>
<img width="644" height="244" alt="Step 6" src="https://github.com/user-attachments/assets/6bce5c3d-c335-4a82-a25f-b705596bac03" />
</p>
<p>
SLA Plan -> Choose SLA Plan (I chose Sev-A) -> Input optional update -> Update 
<p>
<img width="639" height="244" alt="Step 7" src="https://github.com/user-attachments/assets/5c50b4e8-42d3-4638-b612-c4be03c25518" />
</p>
<p>
Help Topic -> Choose Help Topic (I chose Report a Problem / Business Critical Outage) -> Input optional update -> Update
<p>
<img width="642" height="242" alt="Step 8" src="https://github.com/user-attachments/assets/b207ef4a-fadd-4070-8dc3-999a2afddf4e" />
</p>
<p>
Update user on progress via post reply in Ticket Thread -> Input reply -> Post Reply
<p>
<img width="948" height="849" alt="Step 9" src="https://github.com/user-attachments/assets/f2082f58-6662-45d2-aebc-4fdc236964ec" />
</p>

<h4>Working Ticket as Agent</h4>
<p>
Agent log in via http://localhost/osTicket/ -> 
</p>
<p>
<img width="907" height="556" alt="Step 3" src="https://github.com/user-attachments/assets/1b157f9c-8152-41e7-9a29-92ab47b87659" />
</p>
<p>
Agent Panel -> Tickets -> Click Online Banking ticket
<p>
<img width="957" height="359" alt="Step 10" src="https://github.com/user-attachments/assets/b532d4b6-82fa-4076-a06e-4bd5f90b282c" />
</p>
<p>
Claim the ticket by reassigning the ticket to yourself
<p>
<img width="639" height="279" alt="Step 11" src="https://github.com/user-attachments/assets/0d508071-40ac-4710-b4d8-e99a345d64c0" />
</p>
<p>
Fix the issue and update the user via the Ticket Thread -> Input reply -> Post Reply
<p>
<img width="961" height="161" alt="Step 12" src="https://github.com/user-attachments/assets/37dbcdb1-1d87-46b5-b80c-85fc3fe46aee" />
</p>
<p>
Close ticket by changing ticket status to resolved -> Status -> Resolved -> Input optioanl update -> Close
<p>
<img width="642" height="215" alt="Step 13" src="https://github.com/user-attachments/assets/d7943be4-5706-4c84-a231-5c0950eb9148" />
</p>
<p>
Ticket resolved and closed
<p>
<img width="951" height="355" alt="Step 14" src="https://github.com/user-attachments/assets/ded11ed6-80f0-4c75-8d1f-0eba2f9c6e4f" />
</p>










