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

# Milestone 4.3 Ubuntu Server Base VM and Linked CLones