# Active-Directory-Home-Lab
NOTE: This Lab was created using the assistance of the TCM Security Practical Help Desk Course. All of the notes, however, are my own as I took them and created my own step-by-step process from the course. I encourage you to check out the TCM Security Practical Help Desk Course.

Using VirtualBox, this repo shows how to Download and Install Windows 2025 Server. It will also show how to configure it as a domain controller. In addition, we will create Domain Users, Attach another Windows 11 Virtual Machine to the Domain, create OUs+Groups, GPOs, and Reset Passwords.

Task 1
Here we will learn more about Active Directory.

What it is, different components, setting up our own AD Lab, configuring our own domain controller, and attaching Windows VM to domain controller, and create some AD users to perform administration task on then, setting group policies and resetting passwords

Task 2
This will be only a full slideshow. Rest will be in the lab.

What is AD?
Its a directory
AD is Microsoft's directory service
AD Contains
Name
Email
Username
Password
Resources they can access
What computers they can login to
What you can do on those computers

Contains names of users, usernames, emails, and what you can do on those computers

Why Active Directory?
Centralized IAM for users and resources in an organization
Ease of administration by having centralized source of truth.
Enhanced Security, and much more
Single point for backup and recovery 

Physical Components of AD
Domain Controller
Server (physical or azure)
Hosts AD Database
Responds to authentication requests
Process logins
Enforces policies
AD Database (NTDS.dit)
Stores the data for the directory
Stores log files
Structure of the DB is called the Schema

Logical Components of AD
What provide structure to how enviornment is laid out
Allow for organization and management of users and resources
AD essentially everything inside of the database is considered an object
Some objects are also contains and can hold other objects. Think of them like folders

Domains
One of the top level containers is a domain
Holds a collection of objects
Serves as an administrative boundary for managing the objects inside of it
Can enforce security and policy settings across all objects inside the domain
Domains are referred to by their domain name in this
Frequently this will line up with an organizations registered


Organizational Units
A container object inside of domains
Used to group together other objects
Lowest level container that can allow admin privileges over it
Lowest level container that can have group policies applied to it
Frequently organizations will split up departments into OUs

Non-Container Objects
Users
Computers
Groups
Printers
Group Policy Objects

Forests and Trees

Domains can be in a domain tree. Multiple domains with contiguous names (NA, EU). Often used to connect regions together.

Trees tied together in a Domain Trust. These create a Forest.

Putting it All Together. Think about OUs as different depts in a company with users and policies inside of them

Task 3 - Downloading Server 2025 Now
Steps for Downloading Microsoft Server so we can build Domain Controller
Google Microsoft Evaluation center
Click on link
Click Windows Server 2025 
Note at the time you are taking this it will be Windows Server 2025, other steps are the same)
Download the ISO under Get started for free
Make up name, email, region, phone, etc. (doesn’t need to be real emails or phone numbers to download. Better to make it up so you can repeat the process)
Download the English 64-bit edition
Save ISO to machine. Takes about 10 min to install.



Task 4 - Installing Server 2025 as a VM
Steps for Downloading Windows Server 2025 as a VM
Open Virtual Box
Click New
Name it Windows Server 25  or PHD
Select where you want your VMs installed
Choose ISO image you downloaded
Check the “Skip Unattended Installation Box” or uncheck “Proceed with unattended Installation” depending on your version of Virtual Box
Under specify virtual hardware Set base memory to 8000 MB and Set Processors to 4
Click Finish
Start the VM
English Language, Time as English, Keyboard US
Install Windows Server
Check Windows Server 2025 Standard evaluation (Desktop Experience)
Accept EULA
Select drive and click next. Let it run and install. May restart a few times
Set administrator password: Tcmphd1234!
In Virtual Box select Devices -> Keyboard -> Insert ctrl+alt+delete to bring up password screen. login to Windows VM with your password
For Diagnostic tools select required only
In Virtual Box Click devices -> Insert Guest Additions CD Image
In your VM you will see CD Drive in the File Explorer. Run the VBoxWindowsAdditionsamd64 installer. Let it install in the VM.
Click Finish and reboot after installing Guest Additions
In Virtual Box click machine -> Take a snapshot. Name it Server 2025 Fresh Install. Can write description as well
In VirtualBox Go into Machine Settings, click network, changed NAT to Bridged Adapter and set to same NIC as your host machine. Pin Server manager to taskbar in Windows VM.
Task 5 - Configuring Server as a Domain Controller

Here we will configure Server to be a domain controller In your Windows Server VM it will open the Server Manager Dashboard. We will work in this screen.
Click Windows settings and go to system Rename the PC. Name it something like DC01.Restart Windows VM.
Reopen Server Manager after logging back in (should launch automatically)
Click Manage -> Add roles and features. Click next
For installation type select Role-Based
Select the server you made (DC01) from the server pool
For server role select Active Directory Domain Services, click add features next
Run with defaults and click next. 
Check restart destination server automatically if required. Allow automatic restarts. Click install
Click Promote to Domain Controller (Can click the flag icon at top of screen next to manage button if you closed window)
Select add a new forest
Specify root domain name: Example LAB.local. Click next
Set a password for the restore mode. Just use same one for your VM account since this is a lab.
Continue through screens and use defaults. Install and Reboot
Log into your new domain administrator account. You will notice username is different
Open Server Manager (should launch by default
Click Manage -> Add roles and features
Select role-based or feature-based installation
Select your computer domain lab
Select Active Directory Certificate Services. Click Add features.
Click next and run through defaults.
Click restart the server automatically if required. Yes for automatic restarts. Install. 
Before closing installation windows Click Configure Active Directory Certificate Services  On the destination Server
Use same credentials
Check the Certification Authority Box
Click next through all screens and use defaults
Click configure and reboot, log back in.
Now server is configured and we made a domain. Take a snapshot.

Task 6 - Creating Domain Users
Here we will add users to our Domain

Steps:
Go to Server Manager
Click Tools -> Active Directory Users and Computers
Click on your LAB.local domain and open its dropdown.
Right click on LAB.Local -> Make a new Organizational Unit named Groups
Select Users OU folder and Drag them all into the Groups OU folder but leave the Administrator and Guest in the Users folder.
Right click on blank space in Users Folder -> New -> User.
Type in whatever name you want for the user. Give them a login as well. Use a name convention like first initiallastname. Click next
Set passwords to something memorable, can do same as lab password since this is a lab. Tcmphd1234!. We will uncheck change password at next logon and check password never expires. (Normally we would not do this in production).
Repeat the process and create three other users.


Task 7 - Attaching Windows 11 VM to Domain
Here we will attach Windows 11 VM to Domain so we can login to the accounts we created
Go to Virtual Box
Click File -> Tools -> Network
Click NAT Networks
Click Create. Select it. Name is AD Network. Click Apply
Go to your Windows 11 VM Settings. Change to NAT Network
Go to Your Windows Server. Go to network settings and change it to NAT Network.
Start both your Windows 11 VM and Your Windows Server VM if not started already
Open the command prompt in your Windows Server VM and run ipconfig. Take note of your IpV4 address.
Type view network connections. Right Click ethernet, properties, click Ipv4, select use the following IP address and type in the IP, subnet, and default gateway you got from ipconfig. Set Preferred DNS to 127.0.0.1. Run ipconfig again to make sure it matches.
Switch Windows 11 VM
Change your PC name in the settings. Rename is to something like WS01 to follow lab convention. Restart your Windows 11 VM.
Open command prompt. Run ipconfig and note the ipv4 address. Click view network connections -> Ethernet -> ipv4 -> Select Use the following IP address. Set the IP address, subnet, and gateway to same as your ipconfig result. This time Set DNS to the IP address of your Windows Server.
In windows 11 VM Search access work or school under account.
Click connect
Click Join this device to a local Active Directory Domain
Put your Domain name. Example LAB.local
Enter in username Administrator and password for that account.
Leave as standard user, click next and reboot. Login using the Admin account on your Windows 11 VM
Go back to Windows 11 Server manager. Click Active Directory Users and Computers.
Now check your computers folder to make sure that WS01 Computer is showing there.
We will stick with our Domain Controller and Windows 11 VM.

Task 8 - Organizational Units and Groups
Organizational Units
Container in AD used to organize and administer objects such as users, computers, groups, and even other OUs
OUs are the smallest administrative unit in AD
Can assign administrative privileges to a user or group for an OU
Can apply Group Policy Objects to an OU to affect all objects within it
Not to be confused with containers

Difference Between OUs and Groups
Groups are another object in AD
Groups can be used to assign permissions and access, for example to shared folders
Groups cannot be used for administration like applying GPOs
OUs can contain groups, groups cannot contain OUs
Objects such as users can be part of multiple groups, but only one OU

Key takeaway: OUs are for creating structure, management, and administration, where groups provide access to resources


Go to Tools -> Active Directory Users and Computers
Open your domain. This is your schema.
Right click on domain -> new -> organizational unitEngin.
Create different organizational units. (Example Engineering, Management, and IT)
Now move your users to different OUs. Move Administrator into IT.
Can create another OU inside the IT OU you created. Create another OU called Administrator and put the Administrator User in there.
Go to your Engineering OU and click new->group
Title it EngineeringShare. Leave scope as global and group type as security, click OK.
Right click on group and add the users to it that are in the OU. Can add someone in a different OU into the group if you want them to have access to those resources even if they are not in that OU.
In Server Manager click File and Storage Services, click Shares, Tasks, New Shares, SMB Share Quick, Put it on C Folder, Share name is EngineeringShare. Take note of remote path to share (\\DC01\EngineeringShare). Go through screens and click Customize Permissions. 
Disable inheritance -> Convert Heritance into Specific Permissions
Remove users except for SYSTEM, ADMINISTRATOR, CREATOR OWNER
Click Add, Security principal Type in EngineeringShare. Add read write and execute permissions to it. Click Apply and OK. Click Next and Create.
Switch to Windows 11 Workstation.
Login with one of the Users you created and added to the Engineering Group. Open file explorer and type in the share location Example \\DC01\Engineering Share. You can create a text document and add it to that share.
Right click on this PC, click map network drive. Set it to something like Z:. Set the folder to \\DC01\EngineeringShare. Click Finish. Now under ThisPC you have that share.
Sign out as that user and switch to another one of the users you created. Try another one of the Engineering Users. They should be able to view the text document. 
Try a user in another OU. They should NOT be able to view the Engineering Share because permissions are tied to the share. Shares are assigned to groups, not OUs.

Task 9 - Group Policy Objects
GPOs are policy settings that control how a machine will behave for a user/group.

We can link GPOs to domains or OUs. GPOs can apply to all objects in the domain or OU. 

Things we could set are limiting access to command prompt, control panel, whether or not you can plug in removable USB, password policies, expiration, length, lockout time.

If there is a setting we want to control you can do it with a GPO.

Since GPOs can be applied behind Domain and OUs we will take a look on how to set one up. Set a Desktop background for engineering dept. 

Steps:
Select an image or create a paint image in your server VM. Save it to desktop of server VM.
Go to Server Manageer
Click File Storage and Servers
Click Shares
Select NETLOGON by right clicking on it. Click open share
Open your server desktop from file explorer and copy and paste your wallpaper jpeg in.
Shift right click and copy as path.
Go to Tools -> Group Policy Management
Go to Domain Forest -> Domains -> Domain Name
Right click on Engineering Domain
Create Group Policy as Domain and link it here
Name is SetEngineeringBackground, click ok
Right click edit the GPO
Under User Configuration -> Policies - Administrative Template -> Desktop -> Desktop -> Desktop Wallpaper. Click on Desktop Wallpaper
Change setting to Enable
Paste location of Wallpaper name. Take out the quotes. Click apply and OK
Close
Switch back to your Windows 11 VM Engineering Users and make sure desktop was changed. 
Login to a user NOT in the Engineering dept to make sure it wasn’t applied to them

Task 10 - Ticket Interrupt
Ticket says

Stop Users Changing Desktop

Prevent Engineering users from changing desktop. Make sure it doesn’t impact other departments.

Solutions
Click tools -> Group Policy Management Editor
Right click on Engineering OU and Create a GPO
Go to User Configuration > Policies > Administrative Templates > Control Panel > Personalization > Prevent changing desktop background in your Group Policy Management Console. Enabled -> Apply -> OK.
Login to Engineering user and try to change desktop in personalization settings, it shouldn’t work
Try logging into another user not in the Engineering OU. They should be able to edit their desktop

Task 11 - Intro to PowerShell
PowerShell lets you perform complex administrative tasks in CLI or writing scripts.

PowerShell could have its own course. Instead of deep diving we will get comfortable with the terminal and some CmdLets as well as how to run scripts.

Go to Windows 11 VM. Recommend logging in as the domain administrator 
administrator@lab.local

Go to start menu and search for PowerShell

You may see

PS C:\Users\Administrator >

Familiar Commands that work in powershell are
pwd
dir
cls
cd
Tab to autocomplete
ls

Modules and CmdLets. These are powerful and small commands. Modules interact with most features like Teams, Exchange, 365 and AD. Some features are built-in.

Syntax are Verb-Noun

Example:
Get-Command -Module Microsoft.Powershell.Management

This shows all cmdlets

More examples below:
New-Item -Name test.txt -ItemType file -Value “hello from Powershell”

Get-Item test.txt

Get-Content test.txt
^similar to cat

Real power in powershell is for installing modules. To install one for Active Directory we will try it out here.

Go to start -> settings -> optional feature -> View features -> Search for RSAT: AD Domain Services and Lightweight Directory Services Tools -> Click add.

Go back to powershell

Test that it was installed:

Get-Module -Name ActiveDirectory -ListAvailable. Should show under ExportedCommands.

Get-Command -Module ActiveDirectory will show you what you downloaded.

One useful cmdlet is GetAdUser.

Example
Get-ADUser tstark -Properties *
^see many details with this command

Try running with a pipe |
Get-ADUser tstark -Properties * | select name, pass*

Task 12 - Automating Tasks with PowerShell
Here we will write a basic script to create an AD User

Login to Administrator onW windows VM

First we will install a code editor. One from MS Store is visual studio code. Install it on the Windows 11 VM.

Click new file, name is Create-ADUser.ps1. Save to desktop. Install the powershell extension.  Open the script editor.

Use this script:
#script to create a new AD user with the parameters passed in by the user

#Getting parameters for script from user
Param (
[Parameter(aAndatory=$true)
[string]$FirstName,

[Parameter(aAndatory=$true)
[string]$LastName,

[Parameter(aAndatory=$true)
[string]$OU,

[Parameter(aAndatory=$true)
[string]$Domain

)

#Generate Random Password
$Password = -join((0x30..0x39)+(0x41..0x5A)+(0x61..0x7A)) | Get-Random -Count 12 | ForEach-Object {[char]#_}
Write-Host “Password Generated as: $Password”

$SecurePassword = ($PAssword | ConvertTo-SecureString -AsPlainText -Force)
#make a call to New-ADUser to create the AD user
New-ADUser `
-SamAccountName $UserName`
-UserPrincipalName $”$Username@$Domain” `
-Name “$FirstName $LastName” ` 
-GivenName “$FirstName `
-Surname $LastName
-AccountPassword $SecurePassword `
-Enabled $true 
-Path “OU = $OU, DC = LAB, DC = local” `
-PasswordNeverExpires $false `
-ChangePasswordAtLogon $true

Now test that it works in the Terminal at the bottom

Run your Script .\Create-ADUser.ps1

Specify your parameters

Use Get-User [username]
^ to confirm if worked

Task 13 - Resetting AD Passwords and Account Lockout Policy
Here we will reset passwords

Steps:
Go to Windows 11 Server Manager Domain Controller
Tools -> Group Policy Management
Right click on Domain LAB.local and create GPO. Call it AccountLockoutPolicy
Right click on the GPO, edit.
Go to Computer Conifugration -> Policies -> Windows Settings -> Security Settings -> Account Policies -> ACcount Lockout Threshold
Define setting by checking the box and set to 3 invalid logon attempts. Click apply and ok. 
Click ok on suggestions
Right click on AccountLockout and click enforce
Go to your Windows 11 Computer and try and lockout your user. Type in a few incorrect password to get them locked out.
Now go back to Windows 11 Server Domain Controller.
Click Tools -> Active Directory Users and Computers
Go to Users . can use the Find Objects button to Search or can go through GUI in smaller organization. Try searching in Entire Directory
Right click on user, select properties, and click Account and uncheck password never expires. Click apply and ok.
Right Click on user and click reset password
Set the temporary password and check User must change password at next logon.
Now go back to Windows 11 Computer. You should see that it makes you create the new password for the user.

In Powershell on the ServerVM you can also reset the password:
Set-ADAccountPassword _Identity [username] -reset
Get-ADUser rhendricks -Properties * | select name, pass*
Set-ADUser -Identity [username] -ChangePasswordAtLogon $true

Task 14 - Section Outro
Here we learned about AD and how its the directory service for MS and how it holds users, computers, printers, access controls. We built our own AD Lab and installed Server 2025 and set it up to be a Domain Controller. We added users and groups to perform administration tasks. We connected Windows VM to domain. We learned about OUs and groups and how they can administer objects and grant permissions. We looked at GPOs and how to enforce policies. We set a background and enforce it so users can’t change it. We looked at powershell and wrote a script. We reset/unlocked accounts in AD.

AD is a complex topic. Much more to learn. Play around and experiment to your heart’s content.

Task 15 - Check-In Quiz

Which of the following are objects in Active Directory? (Computers, Users, Groups)
- All of the above

A system administrator would like to grant administrative privileges over a subset of users in an AD Domain, which AD object should they use?
- Organizational Unit

An organizational unit can contain another organizational unit (True or False)?
- True

A system admin would like to control who can launch powershell within their domain, what AD object should they use?
- Group Policy Object (GPO)

A user can be added to multiple organizational units (True or False)?
- False


