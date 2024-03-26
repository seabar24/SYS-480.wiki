## 6.1 BlueX Network and 6.2 BlueX-fw and more utility functions
> This will have the updated functions for 480-utils.psm1 for New-Network and Get-IP. Plus modifying existing code.

* [480-utils.psm1](https://github.com/seabar24/SYS-480/blob/Home/modules/480-utils/480-utils.psm1)
* [480driver.ps1](https://github.com/seabar24/SYS-480/blob/Home/modules/480-utils/480driver.ps1)

If you're like me and had `pfsense` as your firewall, here's a guide to making a base vyos VM for purposes of cloning in Milestone 6.2: [Vyos Setup](https://github.com/seabar24/SYS-480/wiki/Vyos-Setup)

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

![image](https://github.com/seabar24/SYS-480/assets/71162295/6ed28be6-6660-42ad-8d99-297398beb6ae)

[SYS480 Milestone 6.3 Recording](https://drive.google.com/file/d/1FiUx7cCAFj0pYWHFREPsqORb1X_W5K2E/view?usp=sharing)

## 6.4 Vyos Configuration

First, I made a snapshot of the `fw-blue1` called `Before Ansible`

![image](https://github.com/seabar24/SYS-480/assets/71162295/7ab9c2f6-4aab-4c09-8faa-17b893dedd01)

Then afterwards, I powered it on and ran the following commands to configure the settings for fw-blue1:
```
configure
# Interface setup for eth0
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.200/24
# Interface setup for eth1
set interfaces ethernet eth1 address 10.0.5.2/24
# Gateway and DNS setup
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.4
# DNS forwarding setup
set service dns forwarding listen-address 10.0.5.2
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
# NAT forwarding setup
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
# Setting system hostname
set system host-name fw-blue1
commit
```

This is setup for later, as this will create the static config.boot file needed for the ansible playbook.

Next, I used a `cat /config/config.boot >> config.boot.j2` to put the output of our config.boot file into a jinja template for setting up ansible playbook to use variables made from our [fw-blue1-vars.txt](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/fw-blue1-vars.txt) file. 

I then SCP’d it to my xubuntu wan box to edit it using vscode. (Make sure OpenSSH Server is running on your xubuntu!):

```
scp config.boot.j2 <username>@10.0.17.100:/path/to/directory
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/bf334f29-f1bf-45d4-a0c9-5d5d948a2b25)

Here’s the file that I have edited [config.boot.j2](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/files/vyos/config.boot.j2). Once you are done editing it similar to that, Revert your `fw-blue1` back to `Before Ansible` and then SCP it back to the `/config/config.boot` within fw-blue1.

```
scp config.boot.j2 vyos@10.0.17.103:/config/config.boot 
```
Within `fw-blue1` check to make sure using `cat /config/config.boot | less`:

![image](https://github.com/seabar24/SYS-480/assets/71162295/1d477506-0992-48ed-b172-2af4fc182207)

Now that our fw-blue1 is set, we must create our yaml file to run the ansible playbook. You can create a similar looking playbook from here: [vyos-config.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/vyos-config.yaml)

![image](https://github.com/seabar24/SYS-480/assets/71162295/299231d9-90e4-43b6-aec5-847e259a8f93)

Once everything is saved and ready to go, traverse to the `ansible` directory within your github repo and run the following command:
```
ansible-playbook -i inventories/fw-blue1-vars.txt --user vyos --ask-pass vyos-config.yaml
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/3e547c4d-1e38-46c8-966d-744eeebba0f8)

And a successful SSH to our vyos using the new IP:

![image](https://github.com/seabar24/SYS-480/assets/71162295/f9efe296-d800-4857-b636-ae662a8a7d51)

[SYS480 Milestone 6.4 Recording](https://drive.google.com/file/d/1SixMiK9GEVe2RGnDIL0UbIFICkdI8lj5/view?usp=sharing)

## Reflection

This milestone was a lot tougher than I thought it was going to be. It involved a lot of hours troubleshooting my script and adding the new Functions. As well as creating a new Base VM for vyos, cloning it, and remembering how to use vyos commands. And finally Ansible wasn't too bad, but still took a bit to get the hang of.

## Recordings

* [SYS480 Milestone 6.1 and 6.2 Recordings](https://drive.google.com/file/d/1gZ2r6ctyzsfurD3Q02e3jnSU3UYRBhBw/view?usp=sharing)
* [SYS480 Milestone 6.3 Recording](https://drive.google.com/file/d/1FiUx7cCAFj0pYWHFREPsqORb1X_W5K2E/view?usp=sharing)
* [SYS480 Milestone 6.4 Recording](https://drive.google.com/file/d/1SixMiK9GEVe2RGnDIL0UbIFICkdI8lj5/view?usp=sharing)