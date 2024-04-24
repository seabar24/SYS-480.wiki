# 10.1 Users and Groups

First, I created a CSV List to use for our Domain User's and Groups that we are going to be making. This was done using ChatGPT, and can be found here: [NewVegas.csv](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/NewVegas.csv). It's about 100 Entries.

![image](https://github.com/seabar24/SYS-480/assets/71162295/5a4bb104-55e7-41d1-9679-eb74636bb00c)

Next, I created the following Ansible Playbook to read the CSV file, create the the `Domain Groups`, make randomized passwords for them, create the `Domain Users` and associate them to their groups and give them their password.

It will also create a new csv file with the generated passwords and vault it with `Ansible vault`.

[ad_groups_users.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/ad_groups_users.yaml)

![image](https://github.com/seabar24/SYS-480/assets/71162295/ebf041aa-390f-420e-ae72-fc6e0d43e6d7)

I also updated the [windows.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/windows.yaml) to reflect host in `ad_groups_users.yaml`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/7e807efc-c06f-4636-9963-3763b9aceb4a)

Then I ran the playbook with the following command:
```
ansible-playbook -i inventories/windows.yaml --ask-pass -K ad_groups_users.yaml
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/5bb3320f-fc5b-4171-815f-09fa5ad79563)

![image](https://github.com/seabar24/SYS-480/assets/71162295/7ac4e96e-43fa-46eb-b254-9c81c37dc5f0)

![image](https://github.com/seabar24/SYS-480/assets/71162295/8bdcb91a-6fbb-420f-9b9f-1716e31cc94f)

![image](https://github.com/seabar24/SYS-480/assets/71162295/184fc484-beff-485f-8fb3-7e069daa6d0e)

The passwords for the new users will be added to the `generated_passwords.csv` and be encrypted using `ansible-vault encrypt`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/4b084c3b-25b2-49b3-b8f6-de9a67e894aa)

For viewing the passwords that are randomly generated, you can use the command:
```
ansible-vault decrypt inventories/generated_passwords.csv
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/9ea37e25-ac87-43fa-8ef0-021d04187352)

And your `generated_passwords.csv` will be decrypted!

From here, you can check the new Users and Group by logging in as the Domain Admin and searching for some of the Users and Groups with the following command:
```
Get-ADUser -Identity <user> -Properties MemberOf
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/82daa5e9-6867-4230-83b7-d1064fae0800)

# 10.2 File Services
I ran my `480-utils` script to create a full clone of my `server-2019-core.base` VM. I then powered it on and changed the password for Administrator. I then ran the following command to change the IP from `480-utils`:
```
Set-Windows-IP -VM fs-blue1 -eth Ethernet0 -IP 10.0.5.10 -mask 255.255.255.0 -gate4 10.0.5.2 -nameserver 10.0.5.5
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/db1478bd-1195-4a09-97a1-f132e87b0b6c)

I then made changes again to the [windows.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/windows.yaml) to add the `file_server` as one of the child hosts.

![image](https://github.com/seabar24/SYS-480/assets/71162295/73b930e0-2be9-447f-a24e-2d187949b148)

I then created the [windows-file-server.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/windows-file-server.yaml) to create the file service on the server, joins it to the domain, creates a file share between the Users and Groups, and creates a GPO that will map each Groups Drive's to the Group's file share.

![image](https://github.com/seabar24/SYS-480/assets/71162295/fc89d412-4cfc-4700-ac56-6001e889685b)

It will pull down the [mapping-drives.ps1](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/mapping-drives.ps1) script to Map Drives to each of the File Shares. This will create the Group Policy Object (GPO) as well as creating a Windows ACL to control the access over each File Share. The GPO creation is assigned to each Group added and their drivers so that they won't be able to interact with each.

![image](https://github.com/seabar24/SYS-480/assets/71162295/9836641a-9275-486c-a1ee-f7133593bc8a)

Then I ran the ansible playbook with following command:
```
ansible-playbook -i inventories/windows.yaml --ask-pass -K windows-file-server.yaml
```
![image](https://github.com/seabar24/SYS-480/assets/71162295/6a5a2c94-38fd-4dda-adb2-57e50f736b23)

![image](https://github.com/seabar24/SYS-480/assets/71162295/9b5fe368-24ee-4d87-b0d3-20e62b8e7f3d)

![image](https://github.com/seabar24/SYS-480/assets/71162295/d4f99d3a-d81a-4578-ad16-ec58bb37dd0c)

![image](https://github.com/seabar24/SYS-480/assets/71162295/098bad34-64b5-4a5d-acda-9f42f6f40169)

# 10.3 Windows 10 Workstation
I booted a new Windows 10 Workstation via the `server.2019.gui.base` BaseVM and using the `480-utils` to create a Full Clone.

I updated the [windows.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/windows.yaml) again to add the `workstation` host to the inventories.

![image](https://github.com/seabar24/SYS-480/assets/71162295/fe48b6bf-2159-4033-920d-b8c29bdb45af)

I then made [windows-workstation-server.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/windows-workstation-server.yaml) that domain joins the Workstation to `blue.local`

![image](https://github.com/seabar24/SYS-480/assets/71162295/ea9dd9f3-60af-494d-81a9-16eb9aad30e7)

I then ran the playbook with the following command:
```
ansible-playbook -i inventories/windows.yaml --ask-pass -K windows-workstation-server.yaml
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/5c7e794f-3f04-46e0-82bb-933137ebe821)

Then you can test to see the File Share via File Explorer for two users in different Groups by logging in as them.
# Troubleshooting
A lot of my troubleshooting was spent on the CSV File correctly reading and adding new Domain Groups and Users, since a lot of the names were atypical to the normal Windows Groups and Users. There was losts issues with the ansible vault not creating the the CSV file with the randomly generated passwords, but those eventually worked themselves out by fixing the CSV.

The second biggest headache was making the script for GPO Policies and Mapping Drives. The DC-Blue1 didn't have Group Policy Feature installed and would cause issues with the script running and not properly create mapped drives for each Group.



# Recordings

- [Milestone 10.1 Recording]()
- [Milestone 10.2/10.3 Recording]()