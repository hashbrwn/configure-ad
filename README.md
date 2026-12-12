<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 (21H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Set up a Domain Controller (DC-1) and a client (Client-1) in Azure
- Install Active Directory and create a domain admin account
- Join Client-1 to the domain
- Allow domain users to use Remote Desktop and create users with PowerShell
- Handle account lockouts, password resets and disabled accounts

<h2>Deployment and Configuration Steps</h2>

<h3>1. Set up the Domain Controller and client in Azure</h3>
<p>
<img src="images/01-azure-vms.png" height="80%" width="80%" alt="dc-1 and client-1 virtual machines in the Azure Portal"/>
</p>
<p>
I created a resource group and virtual network, then a Windows Server 2022 VM named <b>DC-1</b> to be the Domain Controller. I set DC-1's private IP to <b>static</b> so it never changes. Then I created a Windows 10 VM named <b>Client-1</b> in the same virtual network and set its DNS server to DC-1's private IP.
</p>
<br />

<h3>2. Test connectivity</h3>
<p>
I disabled DC-1's Windows Firewall for testing, then pinged DC-1 from Client-1 successfully. Running <code>ipconfig /all</code> on Client-1 confirmed that its DNS server was DC-1.
</p>
<br />

<h3>3. Install Active Directory and create an admin account</h3>
<p>
<img src="images/03-ous.png" height="80%" width="80%" alt="ADUC showing the _ADMINS, _CLIENTS and _EMPLOYEES OUs"/>
<img src="images/03-domain-admins.png" height="80%" width="80%" alt="jane_admin in the _ADMINS OU and a member of Domain Admins"/>
</p>
<p>
On DC-1, I installed Active Directory Domain Services and promoted it to a Domain Controller with a new forest, <code>mydomain.com</code>. In Active Directory Users and Computers I created the Organizational Units <b>_EMPLOYEES</b> and <b>_ADMINS</b>, then created the user <b>jane_admin</b> and added her to the <b>Domain Admins</b> group. I used that account as my admin account from then on.
</p>
<br />

<h3>4. Join Client-1 to the domain</h3>
<p>
<img src="images/04-clients-ou.png" height="80%" width="80%" alt="client-1 inside the _CLIENTS OU"/>
</p>
<p>
I joined Client-1 to <code>mydomain.com</code>, and it restarted. Back on DC-1, I confirmed that Client-1 appeared in Active Directory, then created a <b>_CLIENTS</b> OU and moved Client-1 into it.
</p>
<br />

<h3>5. Remote Desktop for domain users and bulk user creation</h3>
<p>
<img src="images/05-employees.png" height="80%" width="80%" alt="The _EMPLOYEES OU with about 2,094 users created by PowerShell"/>
</p>
<p>
On Client-1, I allowed <b>Domain Users</b> to connect with Remote Desktop so regular users can log in. On DC-1, I ran a PowerShell script in PowerShell ISE that created about 2,000 user accounts in the _EMPLOYEES OU, then logged into Client-1 as one of those new users to confirm it worked.
</p>
<br />

<h3>6. Account lockouts, password resets and disabling accounts</h3>
<p>
<img src="images/06-lockout-policy.png" height="80%" width="80%" alt="Domain lockout policy: 5 attempts, 30-minute lockout"/>
</p>
<p>
In Group Policy, I set accounts to lock for 30 minutes after 5 failed login attempts. I then failed a user's login 6 times, saw the account become locked in Active Directory, unlocked it and reset its password. I also disabled the account, saw the error when trying to log in, and re-enabled it. Finally, I reviewed the security logs on both the Domain Controller and the client. These are everyday help desk tasks.
</p>
<br />
