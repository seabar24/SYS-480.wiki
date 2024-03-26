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

### Yaml files 

## Recordings

- [Milestone 7.1 + 7.2 Recording](https://drive.google.com/file/d/16nVsWlB-TZ2Ie1N2LLTE3Dx5387ti0hU/view?usp=sharing)
- [Milestone 7.3 + 7.4 Recording]()