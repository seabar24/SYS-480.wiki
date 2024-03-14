## VM Creation

First, create your VM and name it `480-fw.vyos.base`.

Also have the settings for your Compatibility, Guest OS Family/Version set similar to below:

![image](https://github.com/seabar24/SYS-480/assets/71162295/af714703-5b6d-49a5-b62f-1b30a0e6bcec)

Next, set your Datastore to the larger storage:

![image](https://github.com/seabar24/SYS-480/assets/71162295/d540f216-a104-41c5-81b2-93e0c4a0178a)

Then customize the hardware similar to below:

![image](https://github.com/seabar24/SYS-480/assets/71162295/d7de4f95-eb86-456d-866b-9e4712d236bd)

![image](https://github.com/seabar24/SYS-480/assets/71162295/2f8112bd-54aa-4620-9095-773d5132bd88)


- `CPU`: 1
- `Memory`: 2048 MB
- `Hard Disk`: 8 GB
- `Disk Provisioning`: Thin Provisioned
- `Network Adapters`: 2, and set them to `VM Network`
- `CD/DVD`: Datstore ISO File - vyos-rolling-latest.iso

Once complete, power on the VM.

## Setting up Base VM

Once the VM is powered on and started, login using `vyos` as username and `vyos` as password.

Then run the command:
```
install image
```

From here, select the default options:

![image](https://github.com/seabar24/SYS-480/assets/71162295/771301ae-25b4-4265-8206-501ad6f2705c)

Keep choosing the defaults and when prompted change the default `vyos` password:

![image](https://github.com/seabar24/SYS-480/assets/71162295/361d6298-2804-42cd-a404-b15a793c32a2)

Once done, run a `reboot` when prompted:

![image](https://github.com/seabar24/SYS-480/assets/71162295/a64bed9f-a30c-4d7b-bbbe-8f76eb100bc5)

After the reboot, I went into `configure` mode and deleted the current interfaces within to be used for cloning/base.
```
configure
delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
commit 
save
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/e92c7d6a-e60f-4c8f-9239-c8b7383df0ea)

From there, I set the eth0 interface to use DHCP and have SSH enabled from anywhere into the vyos
```
configure
set interfaces ethernet eth0 address dhcp
set service ssh listen-address 0.0.0.0
commit
save
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/b464ce46-6c03-4e10-a93b-05b439a9d599)

![image](https://github.com/seabar24/SYS-480/assets/71162295/26b8df58-2e81-4d13-9600-e8636e728cf6)

Then I exited and powered off the vm. I edited the settings for the CD/DVD of the VM to `Host Device` instead of `Datastore ISO File`. And finally got a snapshot called `Base`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/a7fee2aa-6eef-40ef-a537-677a235b2b28)
