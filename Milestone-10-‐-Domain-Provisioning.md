# 10.1 Users and Groups

First, I created a CSV List to use for our Domain User's and Groups that we are going to be making. This was done using ChatGPT, and can be found here: [NewVegas.csv](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/NewVegas.csv). It's about 100-150 Entries.

![image](https://github.com/seabar24/SYS-480/assets/71162295/0075aa27-3522-4f39-9b42-1d492b6232eb)

Next, I created the following Ansible Playbook to read the CSV file, create the the `Domain Groups`, make randomized passwords for them, create the `Domain Users` and associate them to their groups and give them their password.

It will also create a new csv file with the genrated passwords and vault it with `Ansible vault`.

[ad_groups_users.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/ad_groups_users.yaml)

![image](https://github.com/seabar24/SYS-480/assets/71162295/b1a23327-e051-48d2-bba8-17a1379b682d)

I also updated the [windows.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/windows.yaml) to reflect host in `ad_groups_users.yaml`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/7e807efc-c06f-4636-9963-3763b9aceb4a)

Then I ran the playbook with the following command:
```
ansible-playbook -i inventories/windows.yaml --ask-pass -K ad_groups_users.yaml
```
# 10.2 File Services

# 10.3 Windows 10