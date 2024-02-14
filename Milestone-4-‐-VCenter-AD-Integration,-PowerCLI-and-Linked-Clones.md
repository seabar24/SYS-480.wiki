# Milestone 4.1 Active Directory LDAPs SSO Provider
> Link to Installing Certification Authority: https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/install-the-certification-authority 

## Installing Windows Certificate Authority

First, ssh from xubuntu-wan to your Windows Domain Controller. We are going to add Active Directory  Certificate Services.

To Install ADCS Certificate Authority via Powershell, run the following command:
```
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
Install-AdcsCertificationAuthority -CACommonName "sean-DC1-CA" -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -credential (get-credential) -HashAlgorithmName SHA512
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/c27436ce-7a88-46b8-9ef6-80134b223b3c)

After that, reboot your computer once successfully installed. And you will see your Certificate Authority in your Server Manager.

![image](https://github.com/seabar24/SYS-480/assets/71162295/318a04f5-ff12-4c71-a88f-b18d49ba6cdf)

## Adding vCenter to the Domain

Now that your CA is added, go into your xubuntu and enter your vsphere environment. From here we are going to add vcenter into our domain.

![image](https://github.com/seabar24/SYS-480/assets/71162295/e7a5cfcc-d834-4b66-8a95-2fb11751f256)

Go to the top left and enter `Administration`

![image](https://github.com/seabar24/SYS-480/assets/71162295/ef233bcf-fdc6-406c-acf6-d77090ab6c33)

From here, go to `Single Sign On` > `Configuration`

![image](https://github.com/seabar24/SYS-480/assets/71162295/a9cc8889-8a08-4f0d-9beb-4b559a810639)

Select `Active Directory Domain` and click `Join AD`

![image](https://github.com/seabar24/SYS-480/assets/71162295/1a039a40-aba3-470a-84dd-3c9c5fc5bd1d)

Enter your AD Credentials and click `Join`

![image](https://github.com/seabar24/SYS-480/assets/71162295/431d8d34-ac3f-4660-bd40-e7f6d6ca6cf7)

And now your vcenter has joined the Domain

![image](https://github.com/seabar24/SYS-480/assets/71162295/0ef6b82f-3a74-4e5f-8148-177264b5629c)

From here, go into `Deployment` > `System Configuration` > Select `vcenter.yourname.local` and `Reboot Node`

![image](https://github.com/seabar24/SYS-480/assets/71162295/b4ef6e4f-4b2d-4e2f-a536-dab996116d36)

Enter your reason for reboot as `SSO` and continue with Rebooting

![image](https://github.com/seabar24/SYS-480/assets/71162295/87bdab0c-ae56-438e-9907-9c6c5479e66e)

## Configuring LDAP

Once rebooting, it will take about 10 minutes for the reboot to take full effect. Vcenter will be down, so continue in an SSH Powershell to run the following commands to add a new OU and Users:

```
New-ADOrganizationalUnit -Name "480" -Path "DC=sean,DC=local"
New-ADOrganizationalUnit -Name "Accounts" -Path "OU=480,DC=sean,DC=local"
New-ADOrganizationalUnit -Name "ServiceAccounts" -Path "OU=Accounts,OU=480,DC=sean,DC=local"
$password = Read-Host "Please enter a password for the vcenterldap user" -AsSecureString
New-ADUser -Name vcenterldap -GivenName vcenterldap -AccountPassword $password -description "ldap binding for vcenter active directory sso" -DisplayName vcenterldap -Passwordneverexpires $true -Enabled $true -path "OU=ServiceAccounts,OU=Accounts,OU=480,DC=sean,DC=local"
```
Output:

![image](https://github.com/seabar24/SYS-480/assets/71162295/93657ea8-cd3a-40c5-9915-16448b5749d0)

Do a reboot of DC1 and run the following command to get the SSL certificate:
```
openssl s_client -connect dc1.sean.local:636 -showcerts
```
Output:

![image](https://github.com/seabar24/SYS-480/assets/71162295/b2d32fed-36cd-4967-8b91-e4878ce96d88)

Copy the Beginning and End of Certificate and paste it into a file called `ldapcert.cert`. You can achieve this by opening a file in vi, and entering `Shift+Insert`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/e1cfda38-c6ce-4305-9a14-68af5e5e271d)

Now, we will enter another SSH session into DC1 and move our Domain Admin to the Accounts OU and create a new vcenter Admin AD-Group.
Run the following commands:
```
Get-ADUser -Identity sean.adm | Move-ADObject -TargetPath "OU=Accounts,OU=480,DC=sean,DC=local"
New-ADGroup -Name "vcenter-admins" -SamAccountName vcenter-admins -GroupCategory Security -GroupScope Global -DisplayName "vcenter-admins" -Path "OU=Accounts,OU=480,DC=sean,DC=local" -Description "Members of this group are vcenter admins"
Add-ADGroupMember -Identity "vcenter-admins" -Members sean.adm


```
Output:

![image](https://github.com/seabar24/SYS-480/assets/71162295/0adcd284-26ea-465c-97f0-e52b93981e11)

From here, login to vcenter and go back to the Configuration menu in Single Sign On. Select `Identity Source` and click `Add`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/97b9fc69-86d9-45b8-9e86-1c41566252bf)

From here, make sure the following fields are filled out. If not manually add them and then click `Add`

![image](https://github.com/seabar24/SYS-480/assets/71162295/712e8dea-2ca1-4dbb-befd-3c10362b8ed7)

![image](https://github.com/seabar24/SYS-480/assets/71162295/67fc9ffe-4e38-40d2-ba2f-001cfeb8b51d)

## Setup for Domain User Login

Head over to Single Sign On Users and Groups > `Groups`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/1d8cf881-7ce3-4fc9-8834-9ded8cd92331)

Edit the `Administrators` group

![image](https://github.com/seabar24/SYS-480/assets/71162295/21dfb305-c213-46b0-9256-849811c4aaf5)

Change `Add Member` to yourname.local and in the search enter `vcenter-admins`. This will add vcenter-admins to the group of Administrators in vcenter. Then click Save.

![image](https://github.com/seabar24/SYS-480/assets/71162295/1474a89b-cee9-42ec-b15c-7f0e453e122f)

Do a reboot similar to before (Deployment>System Configuration > Reboot Node) and try signing into your Domain User

![image](https://github.com/seabar24/SYS-480/assets/71162295/d4337e66-7bc1-439c-ad59-eafdf92d641e)

Finally, go over to Single Sign On again and set the Identity Sources user you added as the Default

![image](https://github.com/seabar24/SYS-480/assets/71162295/0ec3c67a-cd65-41c4-a96d-98a06f42c725)

# Milestone 4.2 Powershell, PowerCLI and Our First Clone
Login to the xubuntu wan and go to this site to download the dependencies for both Ansible and PowerCLI:
[Ansible and PowerCLI Dependencies](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies) 
### Ansible Dependencies Commands
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
```
cat >> ~/.ansible.cfg << EOF                                                              
[defaults]
host_key_checking = false
EOF
```
### PowerCLI Dependencies Commands
```
sudo snap install powershell --classic
pwsh
```
```
Write-Host $PSVersionTable
```
```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```
In xubuntu wan, within the terminal the command `pwsh` is used to use access PowerShell within Ubuntu.

![image](https://github.com/seabar24/SYS-480/assets/71162295/5d713559-ed8e-4636-9a95-61fe7ca4c97f)

Next, within `pwsh`, enter a variable for your vcenter called `$vcenter` and set it equal to your `vcenter.yourname.local`. 

Then connect to your server with the command: `Connect-VIServer -Server $vcenter`

Then enter your vCenter credentials (From Milestone 3 onward, we can login as our Domain Admin for vCenter)

![image](https://github.com/seabar24/SYS-480/assets/71162295/e1cdb76b-4892-4e5e-96bd-f6b7798b30be)

## PowerCLI VMWare Commands

Use the command `Get-VM ` to see a list of your VMs:

![image](https://github.com/seabar24/SYS-480/assets/71162295/7d389322-b1f1-4dda-a904-6e9553d1c0f0)

Set another variable called `$vm` and make it equal to the command:
```
Get-VM -Name DC1
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/d7007439-aab3-457c-a65e-c85f57265913)

Set another variable for snapshots called `$snapshot` (Snapshot named may be “Base” depending on your Milestone 2):
```
$snapshot = Get-Snapshot -VM $vm -Name “sysprepped”
```
Use the command `Get-VMHost` to see the Host VM within vCenter

![image](https://github.com/seabar24/SYS-480/assets/71162295/1fcb351a-721b-4885-ab8c-88a2a6c40f41)

Set another variable called `$vmhost` to get your Host VM:
```
$vmhost = Get-VMHost -Name “super1.sean.local”
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/a6d119f1-659d-4941-a4b4-eac1e8f7cde7)

Use the command `Get-DataStore` to see a list of the Datastores within your vCenter

![image](https://github.com/seabar24/SYS-480/assets/71162295/4a36211d-421b-4394-8924-a9c69eed101d)

Set another variable called `$ds` that is set to get your largest Datastore:
```
$ds = Get-Datastore -Name “datastore2-super1”
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/61e226db-b500-443b-845c-35894e19a3b3)

## Linked Clones
Set the `$linkedClone` for the Linked Clone Name:
```
$linkedClone = “{0}.linked” -f $vm.name
```
Then create a new Linked Clone VM with the following command, using the previous variables in place of the attributes:
```
$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/92153dec-9e76-42f0-9945-678d31c0a2f5)

Create a new variable for a new vm called `$newvm`, we’ll be using the Linked Clone as the VM:
```
$newvm = New-VM -Name “server.2019.gui.base” -VM $linkedvm -VMHost $vmhost -Datastore $ds
```
Wait for the Virtual Machine to be done and check for it by typing `$newvm`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/30e6998a-8fca-4833-9d22-bc4398bc0017)

Then create a new snapshot of the new vm called `Base`:

![image](https://github.com/seabar24/SYS-480/assets/71162295/33bb40ca-7d9b-40fc-9add-c79a208e308d)

Then remove the Linked Clone using the command:
```
$linkedvm | Remove-VM
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/561f10f2-98ba-47a5-a6bb-0813e546a3df)

## PowerCLI Script

[cloner.ps1](https://github.com/seabar24/SYS-480/blob/Home/cloner.ps1) 

# Milestone 4.3 Ubuntu Server Base VM and Linked CLones
Log back into your vcenter and rick-click on your `Host` > `New Folder`>`New VM and Template Folder`

![image](https://github.com/seabar24/SYS-480/assets/71162295/50d4dd24-9974-4f1b-87db-21fa3a5d1bb3)

Name the Folder `PROD`, then repeat and name the second Folder `BASEVM`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/7e2b497c-06ea-49e4-8b68-2df5217231ed)

![image](https://github.com/seabar24/SYS-480/assets/71162295/1dd352d3-5587-47b2-a280-01dbd26cf07a)

![image](https://github.com/seabar24/SYS-480/assets/71162295/3fc85019-c9fd-44b4-ab70-4b2a80491f54)

Drag and drop the VMs we are using in `PROD` and the Linked Clone “Base” VMs into `BASEVM`:

![image](https://github.com/seabar24/SYS-480/assets/71162295/85aa0d2a-7f5c-4453-96b4-a6d5445dadf1)

## Ubuntu.22.04-lts Server Base

From here, download the latest version of Ubuntu 22.04 Live Server and add it to your `Datastore2-superX`

Download link: https://ubuntu.com/download/server 

From here, create a new Base VM similar to the settings below:
- Name: `ubuntu.22.04.lts.base`
- Datastore: datastore2-super1
- ESXi 8.0 or Later
- Guest OS: `Linux`
- Guest OS Version: `Ubuntu Linux (64-bit)`

![image](https://github.com/seabar24/SYS-480/assets/71162295/7c403145-fe3d-44e8-9ed3-0ac4150c9402)

- Thin Provisioned
- CD/DVD: `Datastore ISO File` - `ubuntu-22.04.3-desktop-amd64.iso`

Drag `ubuntu.22.04.lts.base` into the `BASEVM` Folder

![image](https://github.com/seabar24/SYS-480/assets/71162295/04fc6994-a798-482c-82db-ce00574dc980)

### Baselining Ubuntu Server

Power-On the VM and go through the following setup:

Select `Install Ubuntu`

![image](https://github.com/seabar24/SYS-480/assets/71162295/f42192cd-dcd1-42c3-9228-d9f09f929b55)

Select `Continue`

![image](https://github.com/seabar24/SYS-480/assets/71162295/a3d008b2-34f2-4ae0-9f8c-7dde58bfaa56)

Select `Minimal Installation` and then select `Continue`. **(Ignore Screenshot)**

![image](https://github.com/seabar24/SYS-480/assets/71162295/01059503-4fee-4d29-915f-5594bdc3c327)

Select `Erase disk and install Ubuntu` then click `Install Now`

![image](https://github.com/seabar24/SYS-480/assets/71162295/557cbab0-990a-489b-b8ab-12b3b925b78b)

Select `Continue`

![image](https://github.com/seabar24/SYS-480/assets/71162295/ce75ea30-a8f6-4806-86bf-2705f2697919)

Select `Burlington (Vermont, United States)` then Select `Continue`

![image](https://github.com/seabar24/SYS-480/assets/71162295/e24b05f1-93cd-4475-9976-938466867aa6)

Enter your credentials for a `deployer` user similar to below:

![image](https://github.com/seabar24/SYS-480/assets/71162295/970fe847-3893-44a3-b330-8c9c35e84a3e)

Click `Continue` and wait until installation is complete. This will take a few minutes.

Then select `Restart Now`

![image](https://github.com/seabar24/SYS-480/assets/71162295/730135b1-52ff-4356-89b3-50b743307a23)

Sign back in as `Deployer` and make sure to install SSH as well as make sure to Update when prompted.

Then Power Off the VM and create a snapshot called `Base`.

## Linked Clone for Ubuntu Server Base

Within xubuntu-wan terminal, run a `pwsh` and create a Linked Clone of the Ubuntu 22.04 lts. (You can follow the [cloner.ps1](https://github.com/seabar24/SYS-480/blob/Home/cloner.ps1) commands up until creating a new vm.)

Once the linked clone is made, we are going to change the Network Adapter via PowerCLI using the command:
```
$linkedvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/d4447ffa-f163-4d7a-83b9-9f61f448aa1d)

# Recording

[SYS480 Milestone 4 Recording](https://drive.google.com/file/d/1ELg9fx9707FrKTxTbyT00HwU6qDVnwgN/view?usp=sharing)
