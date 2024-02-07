## Downloading Windows Server 2019 ISO file

First, download the Windows Server 2019 ISO from the file explorer path: \\rackstation2\CYBER-SHARE\ISOs\SP24\480

Select the `SERVER_EVAL_x64FRE_en-us_1`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/24921561-b0e1-4f3d-9e25-0c183a21fdb6)

Upload the file to your `datastore2`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/316126ca-edea-430d-83f6-19e6cfd6c967)

## SysPreping Windows Server 2019
From here, create a new VM similar to the settings below:

- Thin Provisioned
- CD/ROM: Datastore ISO file - `SERVER_EVAL_x64FRE_en-us_1`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/b20c006c-db81-4cd7-822f-3ef87629d7ae)

![image](https://github.com/seabar24/SYS-480/assets/71162295/c928643f-3691-4301-918f-7c0f30a39973)

![image](https://github.com/seabar24/SYS-480/assets/71162295/d068575f-8255-4345-a2c9-855fdecc087a)

Power on Windows Server and go through the following Install pages:

Boot Normally

![image](https://github.com/seabar24/SYS-480/assets/71162295/bd26acec-bf77-4522-9a49-723b2622c0b4)

"Press Any Key to Boot from CD"

![image](https://github.com/seabar24/SYS-480/assets/71162295/a36d05fa-4d74-4909-96a5-98c459ac794e)

Select `Windows Server 2019 Standard Evaluation (Desktop Experience)` then Click `Next`

![image](https://github.com/seabar24/SYS-480/assets/71162295/84aac649-3413-4e69-94bb-e8ace3f76462)

Select `Custom: Install Windows only (advanced)`

![image](https://github.com/seabar24/SYS-480/assets/71162295/ceef3288-7d7e-489e-9590-2583f95e1afc)

Select empty drive and click `Next`

![image](https://github.com/seabar24/SYS-480/assets/71162295/71027f47-4fb4-4d46-9128-b0a20defed3a)

Wait until install is complete

** **DO NOT SETUP ADMINISTRATOR PASSWORD** **

Instead, enter `Crtl + Shift + F3` to enter Audit Mode to help with SysPrep.

![image](https://github.com/seabar24/SYS-480/assets/71162295/17c380fc-d7aa-4f68-b515-1ad1b6fc15b1)

From here, go into Administrative PowerShell and type in the command `sconfig`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/f62755d4-fa40-45f1-843d-208ecbc6550a)

Select Option `9` and change the timezone to Eastern Standard Timezone

![image](https://github.com/seabar24/SYS-480/assets/71162295/b9456cbe-811a-4c50-8b15-0fa541e1ee13)

![image](https://github.com/seabar24/SYS-480/assets/71162295/7bf93ef8-1ed6-4c2a-a373-b2dae6aac152)

Also set Windows Update to `Manual` via option `5`

![image](https://github.com/seabar24/SYS-480/assets/71162295/c3d7bd8c-1e22-4d02-bc1a-d024517b885c)

Once done, select option `6` and start Installing Updates

![image](https://github.com/seabar24/SYS-480/assets/71162295/f4eec342-b951-4323-be55-3d09699b167e)

- Select (A) for All Updates
- This will take about 30 mins to an hour

![image](https://github.com/seabar24/SYS-480/assets/71162295/e2d8b88b-32ac-4c40-b279-5a81641efbbe)

Restart and then repeat Installing Updates until there are none left.

### Installing VmWare Tools

Within the ESXi Host, rick-click on `DC1`.

From here select `Guest OS` > `Install VMWare Tools`.

Go back into `DC1` and run through the VMWare Tools Setup Wizard.

![image](https://github.com/seabar24/SYS-480/assets/71162295/47f3fa25-c9c5-491e-9e22-6dd5ad1e142c)

- Select `Typical` as Install and wait for it to finish.

![image](https://github.com/seabar24/SYS-480/assets/71162295/af6d6540-646d-4c8d-a423-97af017c807d)

### Finishing up SysPrep

Download script from here: [SysPrep](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1) or do a `wget` similar to the command below: 

![image](https://github.com/seabar24/SYS-480/assets/71162295/c9832615-82da-40cf-b33c-159f0e97926a)

Edit the script in Windows Powershell ISE to look similar below:

![image](https://github.com/seabar24/SYS-480/assets/71162295/864aa901-432e-4108-a859-3362679f86af)

Save the file and run these commands in PowerShell to allow for the script to run

![image](https://github.com/seabar24/SYS-480/assets/71162295/c7213ee0-6731-4a5e-9848-46c417849a2d)

Restart and run the `C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml` in a Powershell.

This will power off your Windows Server 2019 box and you are complete with Sysprep!

## Adding AD DS, DNS, and DHCP

Add an Administrative Password. Remember this!

![image](https://github.com/seabar24/SYS-480/assets/71162295/8884d251-d921-4840-8521-097b63e82964)

Go within the Powershell and enter the following configuration for the Network Adapter

![image](https://github.com/seabar24/SYS-480/assets/71162295/dde67ece-7619-4ae7-ab72-eb6123437d3c)

The Default Gateway and DNS will be set to the pfsense gateway.

Return to the sconfig menu and change the computer name to `DC1`.

**FROM HERE WE WILL BE EXECUTING THE INSTALL FROM XUBUNTU INSTEAD OF DOING IT DIRECTLY**

Run a ssh command to your deployer user on Windows similar to the screenshot below:

```
deployer@10.0.17.4
```
![image](https://github.com/seabar24/SYS-480/assets/71162295/1f013339-83c8-49d1-b363-f989409071f4)

Enter the deployer password and you are now ready to deploy AD, DNS, and DHCP onto you Windows box from Xubuntu.

![image](https://github.com/seabar24/SYS-480/assets/71162295/d16c8f38-1d2b-4970-a32f-048b6733f51a)

Run the following commands to Install ADDS, DNS, and DHCP:

```
# AD Install
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "sean.local"
# Creating New AD User
$password = Read-Host "Please enter a password for the sean.adm user" -AsSecureString
New-ADUser -Name sean.adm -AccountPassword $password -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members sean.adm
Add-ADGroupMember -Identity "Enterprise Admins" -Members sean.adm
# Adding DNS
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “17.0.10.in-addr.arpa.dns”
Add-DnsServerResourceRecordA -CreatePtr -Name "vcenter" -ZoneName "sean.local” -AllowUpdateAny -IPv4Address "10.0.17.3"
Add-DnsServerResourceRecordA -CreatePtr -Name "fw-super1" -ZoneName "sean.local" -AllowUpdateAny -IPv4Address "10.0.17.2"
Add-DnsServerResourceRecordA -CreatePtr -Name "xubuntu-wan" -ZoneName "sean.local" -AllowUpdateAny -IPv4Address "10.0.17.100"
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.sean.local."
# Adding DHCP
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
# Adding DHCP Scope
Add-DHCPServerv4Scope -Name “sean-scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DHCPServerv4Scope -ScopeID 10.0.17.0 -Name “sean-scope” -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain dc1.sean.local -DnsServer 10.0.17.4 -Router 10.0.17.2
# Finishing DHCP in Domain Controller
Add-DhcpServerInDC -DnsName "dc1.sean.local" -IPAddress 10.0.17.4
Restart-service dhcpserver
```
### RDP to Windows from Linux
To enable RDP on Windows through Powershell, run the following command:

```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0 
```
And then to let it through the firewall, run the command:
```
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

From here you can pick your favorite free RDP service, I choose [remmina](https://remmina.org/) as it was pretty straightforward to setup. But you can also choose [xfreerdp](https://www.freerdp.com/) as an alternative.
## Recording

[SYS480 Milestone 2 Recording](https://drive.google.com/file/d/1DQqqH44CeEBsEoUAx-Wntl5z2EUeFRlR/view?usp=sharing)