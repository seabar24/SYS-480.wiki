## Rocky Linux Configuration
Here are step-by-step screenshots of configuring a Rocky Linux VM:

First is to `Create a New Virtual Machine` within your vcenter and place it within the `BASEVM` folder for later use.

![image](https://github.com/seabar24/SYS-480/assets/71162295/2decc867-2957-4c22-a5f6-807a717d1304)

Select your largest storage type (Mines was datastore2-super1):

![image](https://github.com/seabar24/SYS-480/assets/71162295/f85faf1a-7488-44db-9d75-bbed72d5739f)

Choose `ESXi 8.0 or later` for compatibility:

![image](https://github.com/seabar24/SYS-480/assets/71162295/6b79b5d9-92a5-49e7-a867-de0f1515a053)

For Guest OS select `Linux` and `Red Hat Enterprise Linux 9 (64-bit)` or 10:

![image](https://github.com/seabar24/SYS-480/assets/71162295/9995cd35-f181-489a-9e0c-9e3e09db2fd0)

Then customize your hardware similar to below:

![image](https://github.com/seabar24/SYS-480/assets/71162295/c6de482b-8d81-4161-9ccd-45ef6d846b14)

![image](https://github.com/seabar24/SYS-480/assets/71162295/8554b199-82c6-4dca-b1ee-3c57558f026d)

- `Thin Provision` on Hard Disk
- Network Adapter: `480-WAN`
- Datastore ISO File: `Rocky-9.3-x86_64-minimal.iso`

Power On the VM and pick the following options for installing Rocky:

![image](https://github.com/seabar24/SYS-480/assets/71162295/353ff487-4ad8-4b5f-bfe8-44cdb77b1bd1)

Select English and continue:

![image](https://github.com/seabar24/SYS-480/assets/71162295/060b2c76-7bd3-4434-8175-bab7b4554bcb)

First, we are going to select `Installation Destination` and make sure our `VMware Virtual Disk` is selected:

![image](https://github.com/seabar24/SYS-480/assets/71162295/5ac54c41-a3e7-40ac-827e-14765d2c9714)

![image](https://github.com/seabar24/SYS-480/assets/71162295/f9ff607f-2467-4bf0-a6eb-219ce9ea0b20)

Next, we are going to create our `deployer` user and set a password for them. As well as checking `Make this user administrator`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/2c8fa4f4-2e03-4994-8105-3dcd0137cd3f)

After both of those are done, we can click `Begin Installation` and start installing Rocky:

![image](https://github.com/seabar24/SYS-480/assets/71162295/0cbebc9d-c9df-46f3-a578-4288292ba83f)

![image](https://github.com/seabar24/SYS-480/assets/71162295/f9df659e-47a8-456c-a98e-c784e5a6928e)

The installation will take a little while, but once it's complete we can switch the CD/DVD from Datastore ISO File to Client Device:

![image](https://github.com/seabar24/SYS-480/assets/71162295/f0adab8c-7e75-44b5-8c6d-cd7a97581da0)

Go back into the Rocky box and sign-in. Then use the following command to run a script to cleanup and prep our Rocky box for cloning:
```
curl -O https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
sudo bash rhel-sealer.sh
```

Once the script is done running, Power down your Rocky box and create a screenshot called `Base` and then you're complete:

![image](https://github.com/seabar24/SYS-480/assets/71162295/cb11a4b2-223e-4ad7-93d8-2c3bc3a3880d)

## Ansible DHCP w/ Blue1 

### Static Route
Before we can start with Ansible DHCP Services, we must set a Static Route for our `fw-blue1`.

This is the process for setting it up within pfsense. First we will be going to our pfsense site in our `xubuntu-wan` box and clicking on `System` > `Routing`

![image](https://github.com/seabar24/SYS-480/assets/71162295/d8febb2a-deb4-46bc-a2c7-27078f857221)

From here, we will be adding a gateway for our Firewall to use for setting the Static Route. Click `Add` under `Gateways` and add the following gateway:

![image](https://github.com/seabar24/SYS-480/assets/71162295/57ce1723-974e-49dd-8266-a6eb521cb89f)

![image](https://github.com/seabar24/SYS-480/assets/71162295/1e7be2cb-75d6-4f56-8184-63d6196f462b)

Once it's saved, we will be going over to the `Static Route` tab and clicking `Add`. Then add the following Static Route:

![image](https://github.com/seabar24/SYS-480/assets/71162295/8a6ba686-4817-4c41-a2e5-47553239805e)

Once we save that, `fw-blue1` should now have a static route to it!

![image](https://github.com/seabar24/SYS-480/assets/71162295/66169b4f-4f97-48c4-8d8a-6f13d018df4c)

### Yaml files 

To add DHCP Services using Ansible, we will need to create a new `inventories` file for our `fw-blue1` to have a variables.

[fw-blue1-vars.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/fw-blue1-vars.yaml)

![image](https://github.com/seabar24/SYS-480/assets/71162295/97ef1104-83b9-4007-a4a3-9618733bf883)

Then, create the Ansible Playbook that will run to make the DHCP Services available on `fw-blue1`.

[vyos-blue1-config.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/vyos-blue1-config.yaml)

![image](https://github.com/seabar24/SYS-480/assets/71162295/d9b7d9e3-9640-4fdb-9ed0-0329cfdc0847)

Then run the following command to run the playbook:
```
ansible-playbook -i inventories/fw-blue1-vars.yaml --user vyos --ask-pass vyos-blue1-config.yaml
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/ac23756a-f6df-4cf7-bedf-6afbf23cafa0)

Using our updated [480-utils.psm](https://github.com/seabar24/SYS-480/blob/Home/modules/480-utils/480-utils.psm1), we can create 3 Rocky VM clones and set them to `BLUE-LAN`. Then using the `Get-IP` Function to see their newly given DHCP Addresses.

![image](https://github.com/seabar24/SYS-480/assets/71162295/bf59a412-4162-42a4-a721-c2633237e755)

## Rocky and Ubuntu Ansible
For this Ansible Playbook, we will be setting up a vars yaml for linux boxes. This will be useful as we can run playbooks for both Rocky and Ubuntu simultaneously!

First, I ran the [480-utils.psm1](https://github.com/seabar24/SYS-480/blob/Home/modules/480-utils/480-utils.psm1) and [480driver.ps1](https://github.com/seabar24/SYS-480/blob/Home/modules/480-utils/480driver.ps1) scripts to create 2 ubuntu clones based off my `ubuntu-22.04-live` BaseVM.

Then I created the vars.yaml file called [linux.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/inventories/linux.yaml)

![image](https://github.com/seabar24/SYS-480/assets/71162295/6732c0d1-59af-49ce-aa14-a5fada774daf)

For IP Addresses, those can be switched around to the DHCP Address given (if like me you had to delete and recreate clones multiple times this will occur!)

And for the `public_key` you can either create one, or if you're like me and have your github repo cloned and added with SSH to your `xubuntu-wan` box. You can instead copy your public key within you `~/.ssh/authorized_keys` and paste it into the `public_key` under `vars`.

### Rocky
For Rocky, I created the following .yaml file called [rocky-playbook.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/rocky-playbook.yaml)

![image](https://github.com/seabar24/SYS-480/assets/71162295/6da502db-0f02-45c7-81e8-e437965fdb16)

Then I ran the following command to run the playbook:
```
ansible-playbook -i inventories/linux.yaml --ask-pass rocky-playbook.yaml -K
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/23b2083f-7225-427d-ae7d-cf4c5ab1f898)

Using `Get-IP` we can see that the IP Addresses have changed:

![image](https://github.com/seabar24/SYS-480/assets/71162295/193b4dd8-a536-495d-a376-a86ab14eb326)

### Ubuntu
For Ubuntu, I created the following .yaml file called [ubuntu-playbook.yaml](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/ubuntu-playbook.yaml). This is similar to the `rocky-playbook.yaml` with the only difference really being in `Setup Netplan` instead of `Nmcli`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/a4f77c26-064c-4d60-a77c-1b61959e4b5e)

I also made a netplan file called [netplan.yaml.j2](https://github.com/seabar24/SYS-480/blob/Home/modules/ansible/files/vyos/netplan.yaml.j2) within `files/vyos` for it to pull from when creating the netplan.

Then I ran the following command to run the playbook:
```
ansible-playbook -i inventories/linux.yaml --ask-pass ubuntu-playbook.yaml -K
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/41160693-91ea-457c-9f98-dd0cf594dbe0)

Using `Get-IP` we can see that the IP Addresses have changed:

![image](https://github.com/seabar24/SYS-480/assets/71162295/7f66258f-b23a-4bbb-8835-511fbd6dced9)

## Recordings

- [SYS480 Milestone 7.1 + 7.2 Recording](https://drive.google.com/file/d/16nVsWlB-TZ2Ie1N2LLTE3Dx5387ti0hU/view?usp=sharing)
- [SYS480 Milestone 7.3 + 7.4 Recording](https://drive.google.com/file/d/1Qnzd7xZv6TepNiqFP5YD6uQ8j5laxJlz/view?usp=sharing)

## Trouble with the Lab

My biggest issue with the lab was that when cloning my ubuntu servers, I realized that the ISO I had was for `ubuntu-22.04-desktop.iso`. This caused the DHCP Services to not work and I had to make a new Base VM with an `ubuntu-22.04-live.iso` instead. But then I ran into issues with that as it's a common problem with trying to update/install a full Ubuntu server on that. The workaround was setting my Hard Disk from the default 25 GB to 30 GB, and when given the option for `Ubuntu Server` or `Ubuntu (minimal)` I went with minimal. Then when installing and given the chance to reboot/cancel update I went with that.

But then that caused further issues with SSH for Ansible and I ended up downloading `ubuntu-22.04.4-live.iso` and created a new BaseVM. Then I repeated the process like before, but didn't choose `minimal` install and the mirrors seemed to work for this version. I was able to successfully install it.