## 6.1 BlueX Network and 6.2 BlueX-fw and more utility functions
> This will have the updated functions for 480-utils.psm1 for New-Network and Get-IP. Plus modifying existing code.

* [480-utils.psm1](https://github.com/seabar24/SYS-480/blob/Home/modules/480-utils/480-utils.psm1)
* [480driver.ps1](https://github.com/seabar24/SYS-480/blob/Home/modules/480-utils/480driver.ps1)

[SYS480 Milestone 6.1 and 6.2 Recordings](https://drive.google.com/file/d/1gZ2r6ctyzsfurD3Q02e3jnSU3UYRBhBw/view?usp=sharing)

## 6.3 Ansible Ping
### Installing Ansible

Within your xubuntu-wan VM, we will be installing Ansible.

Make 2 new directories within your Github repo called `ansible` and `inventories`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/ce7b6e82-f319-413f-858b-44cce8ffa598)

Then, run the following commands to download the Ansible dependencies:
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
Make sure to cat the `~/.ansible.cfg` file with this command:
```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

Within your `inventories` directory, create a new file called `fw-blue1-vars.txt`.

Make it similar to this file here: [fw-blue1-vars.txt](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/fw-blue1-vars.txt)

[SYS480 Milestone 6.3 Recording](https://drive.google.com/file/d/1FiUx7cCAFj0pYWHFREPsqORb1X_W5K2E/view?usp=sharing)

## 6.4 Vyos Configuration

[SYS480 Milestone 6.4 Recording]()

## Reflection

This milestone was a lot tougher than I thought it was going to be. It involved a lot of hours troubleshooting my script and adding the new Functions. As well as creating a new Base VM for vyos, cloning it, and remembering how to use vyos commands. And finally Ansible wasn't too bad, but still took a bit to get the hang of.

## Recordings

* [SYS480 Milestone 6.1 and 6.2 Recordings](https://drive.google.com/file/d/1gZ2r6ctyzsfurD3Q02e3jnSU3UYRBhBw/view?usp=sharing)
* [SYS480 Milestone 6.3 Recording](https://drive.google.com/file/d/1FiUx7cCAFj0pYWHFREPsqORb1X_W5K2E/view?usp=sharing)
* [SYS480 Milestone 6.4 Recording]()