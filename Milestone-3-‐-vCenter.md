## Installing vCenter

### Mounting VmWare ISO to Xubuntu WAN
To begin, we are going to right-click on our xubuntu vm and change the CD/DVD to Datastore ISO file. We will be getting the VMWare ISO file from Datastore 2.

![image](https://github.com/seabar24/SYS-480/assets/71162295/3f3eb380-8450-47b2-838f-8f7bfccc0a89)

Select `VMWare-VCSA-all-8.0.0-20519528.iso`

![image](https://github.com/seabar24/SYS-480/assets/71162295/27f55ab6-a849-4c6f-9942-94083f3b3dd7)

From here, go into your xubuntu vm and mount the VMWare ISO.

![image](https://github.com/seabar24/SYS-480/assets/71162295/2a267a9a-ca24-4f52-9e7c-aca96061b15e)

From here, we are going into the `VMWare VCSA` and choosing vcsa-ui-installer.

![image](https://github.com/seabar24/SYS-480/assets/71162295/31a063d1-cbf7-43da-8453-5529d4a60e91)

Then going into `lin64`

![image](https://github.com/seabar24/SYS-480/assets/71162295/56b7eac4-29a6-4412-9c76-f5e24742dff9)

Then select `Installer`, this will bring up the UI menu for Installing vCenter

![image](https://github.com/seabar24/SYS-480/assets/71162295/b8de4340-f515-41db-89f0-a4acc74459a0)

![image](https://github.com/seabar24/SYS-480/assets/71162295/fe2454c0-9099-4b68-ac36-cd08aa387061)

### Installing vCenter

Select `Install` and click next.

![image](https://github.com/seabar24/SYS-480/assets/71162295/a2a9117e-8bd2-47c6-b35f-edc7d9f90fbd)

Accept terms of the license agreement and click next

![image](https://github.com/seabar24/SYS-480/assets/71162295/5876043a-a8b0-4e33-9f34-fc9693468ff8)

Next, you will be entering the vCenter Server deployment target. We are gonna set this to our ESXi address (Alternatively, you can add your ESXi Host to your DNS A/PTR Records and use your superX.yourname.local as the name).

![image](https://github.com/seabar24/SYS-480/assets/71162295/7eb96264-06dd-4b46-b987-1107102328e0)

Confirm your certificate warning

![image](https://github.com/seabar24/SYS-480/assets/71162295/3241f819-eb08-4314-982d-78da61ff2bd7)

Set the name for the VM to `vcenter` and the root password for the VM.

![image](https://github.com/seabar24/SYS-480/assets/71162295/fbb594ff-f86b-461d-8824-4c36876a35e2)

Select deployment size to what is below:

![image](https://github.com/seabar24/SYS-480/assets/71162295/c989f3d0-c5ea-44a4-a3c7-0725281d19f8)

Set the datastore to the larger of the two and make sure `Thin Disk Mode` is selected for Thin Provisioning

![image](https://github.com/seabar24/SYS-480/assets/71162295/41fd8ab3-8015-40fd-8611-54045c10345b)

Finally, we are going to configure the network similar to below:

![image](https://github.com/seabar24/SYS-480/assets/71162295/fe33aa40-1855-4a34-b28c-c5104f583cf3)

- Network: 480-WAN
- IP Address: 10.0.17.3
- Subnet: /24
- Default Gateway: 10.0.17.2
- DNS: 10.0.17.4

Once done, click `Finish` and wait for Stage 1 of Deployment to finish. This will take about 5-10 minutes.


## Creating Datacenter

## Adding ESXi to vCenter

## Recording