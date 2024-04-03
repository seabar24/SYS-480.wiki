# 9.1 Server Core Linked Clone

## SysPrep Windows Server Core

Hardware Configuration:

![image](https://github.com/seabar24/SYS-480/assets/71162295/780300d3-b842-4ca7-89c9-f05a51d90d15)

ISO File `SERVER_EVAL_X64FRE_en-us_1.iso`

![image](https://github.com/seabar24/SYS-480/assets/71162295/ecb41b03-638b-4228-853c-4f133addcf2c)

- Thin Provisioned Hard Disk
- Network Adapter: 480-WAN
- Datastore ISO FIle for Install

Similar to SysPrep for Windows Server 2019 for installing [Windows Server 2019](https://github.com/seabar24/SYS-480/wiki/Milestone-2-%E2%80%90-AD#syspreping-windows-server-2019) with some differences:

- Instead of `Windows 2019 Server Standard Evaluation (Desktop Experience)` choose `Windows 2019 Server Standard Evaluation`
- Once Install is complete, **WE WILL BE SETTING UP ADMINISTRATOR PASSWORD!**

When getting to `Install VMWare Tools` Click on it 

![image](https://github.com/seabar24/SYS-480/assets/71162295/d369774c-54af-4761-8580-25e18b796b88)


Then within the Server, run the command:
```
D:\setup64.exe
```

Go through the default options for installing VMWare Tools and then continue following along with SysPrep here: https://github.com/seabar24/SYS-480/wiki/Milestone-2-%E2%80%90-AD#finishing-up-sysprep 

- Can use `notepad windows-prep.ps1` to edit the windows-prep.ps1 file
- When met with this:

  ![image](https://github.com/seabar24/SYS-480/assets/71162295/cb49d364-e43d-4b20-9d1b-ff58239f4216)

  Just press ok and run a `shutdown /r` to restart and continue with the SysPrep

Once Powered Off and `CD/DVD` is switched from `Datastore ISO File` to `Client Device`. Make a snapshot called `Base` for making Clones.

![image](https://github.com/seabar24/SYS-480/assets/71162295/465ca08b-ac01-4bc2-9b54-b8444ba07c65)

## Post-Provisioning DC-Blue1

Create a new function within [480-utils.psm1](https://github.com/seabar24/SYS-480/blob/Home/modules/480-utils/480-utils.psm1) called `Set-Windows-IP` for setting up the Network on Windows Machines:

![image](https://github.com/seabar24/SYS-480/assets/71162295/0f9e4ad0-fa47-4468-9aec-1963f39aa766)

Then run your `480-utils.psm1` and `480driver.ps1` script to create a new Clone of our `server-2019-core.base` named `dc-blue1`. 

This is for making a Domain Controller on the `BLUE1` network.

After `dc-blue1` is created, run your `Set-Windows-IP` function and add the following to the parameters.

![image](https://github.com/seabar24/SYS-480/assets/71162295/31243b57-fdcc-4919-856d-13f7942262b8)

After that try an `ssh deployer@10.0.5.5` and if successful, you should be connected to dc-blue1!

![image](https://github.com/seabar24/SYS-480/assets/71162295/29c57efa-69fc-4000-9dbd-7e2916ae09f2)

![image](https://github.com/seabar24/SYS-480/assets/71162295/347cb3c3-0da7-4ec8-ac45-37cb862e8791)

# 9.2 ADDS Deployment
Make two new yaml files for Active Directory Domain Services install.

[windows.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/windows.yaml) within the inventories directory and [Windows-ADDS.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/Windows-ADDS.yaml)

### windows.yaml
![image](https://github.com/seabar24/SYS-480/assets/71162295/fa8c7596-7e5b-4b06-8f0e-64699e20a988)

### Windows-ADDS.yaml
![image](https://github.com/seabar24/SYS-480/assets/71162295/73c75f9f-9a27-4732-a4cc-0e7d7d13cc7c)

And then I ran the playbook with the following command:
```
ansible-playbook -i inventories/windows.yaml Windows-ADDS.yaml –ask-pass -K
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/9d7cefb0-5259-4841-96c5-799c7a7bcfbb)

Then sshing over as `deployer@10.0.5.5` we can use the following commands to verify the changes made.

```
hostname
whoami
Get-ADGroupMember -Identity “Domain Admins”
Get-ADGroupOrganizationalUnit -LDAPFilter ‘(name=*)’ -SearchBase ‘OU=BLUE1, DC=BLUE1,DC=LOCAL’ | Format-Table Name
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/629be88a-9aa1-4d48-b27a-e4e7cacd8964)

# Recordings

- [SYS480 Milestone 9.1 Recording]()
- [SYS480 Milestone 9.2 Recording]()