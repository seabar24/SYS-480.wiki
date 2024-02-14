# Installing vCenter
> Link to download vcenter ISO file: https://cios.dhitechnical.com/VMware/VMware%20vSphere%208/VMware%20vCenter%208/
## Mounting VmWare ISO to Xubuntu WAN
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

## Installing vCenter - Stage 1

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

![image](https://github.com/seabar24/SYS-480/assets/71162295/df8c4f3b-b5a0-4bb2-9478-e57f1e5f3d6f)

## Installing vCenter - Stage 2

From here, it will go into Stage 2 of the Deployment. Click next to continue onto configuration.

![image](https://github.com/seabar24/SYS-480/assets/71162295/4b0cb4d0-df26-4208-bea6-324548df2bef)

 Set the Time Synchronization and SSH Access to the NTP server `pool.ntp.org` and `deactivated`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/f64cfe03-2ec2-46a8-b906-e5d5141fc02a)

Log into your vCenter Server

![image](https://github.com/seabar24/SYS-480/assets/71162295/0d80dda0-f04a-4b21-85a7-08b6c91187d0)

For SSO Configuration, use the `vsphere.local` domain (we will change it to our domain later). And enter a password for SSO. Then click next

![image](https://github.com/seabar24/SYS-480/assets/71162295/8c7f546e-a3df-4ecc-9c6e-9027689f40b8)

Uncheck `Join the VMWare’s Customer Experience Improvement Program (CEIP)`. Then click next and Finish.

![image](https://github.com/seabar24/SYS-480/assets/71162295/8d50eea5-b001-4886-85d6-b8711a9c9616)

![image](https://github.com/seabar24/SYS-480/assets/71162295/aa7634b1-e03e-4278-884a-4fd99cac80d4)

Once again, wait for the Install of Stage 2 Deployment to finish. This will take another few minutes.

![image](https://github.com/seabar24/SYS-480/assets/71162295/eaa19101-1317-422c-9fc5-befbbbc3e819)

### Navigating to vCenter
Once done, navigate to your vcenter page shown:

![image](https://github.com/seabar24/SYS-480/assets/71162295/6973766b-614a-44c0-887c-c12fa9635389)

Launch your vSphere Client and login with your administrator@vsphere.local credentials made earlier

![image](https://github.com/seabar24/SYS-480/assets/71162295/2b96d301-b424-4a1c-a09a-e90f6dd3c0cf)

![image](https://github.com/seabar24/SYS-480/assets/71162295/92cc8b6d-3bb4-406a-835d-5a217b263c37)

![image](https://github.com/seabar24/SYS-480/assets/71162295/28377a70-2688-4d8b-99ac-e09ad917cdeb)

## Creating Datacenter
Next, we are going to create the datacenter for our vcenter called `480-yourname`

Right-click on `vcenter.sean.local` and select `New Datacenter`

![image](https://github.com/seabar24/SYS-480/assets/71162295/1cb674f3-2d4c-4385-8a81-2e6dd48a0a1f)

![image](https://github.com/seabar24/SYS-480/assets/71162295/ee56d368-01bd-40be-ae40-a9af17245e46)

## Adding ESXi to vCenter
From here, we are going to add our ESXi Host as a Host of our Datacenter

Right-click on your new Datacenter and select `Add Host`

![image](https://github.com/seabar24/SYS-480/assets/71162295/be46f230-40e7-45c6-b058-0cb9a78fb5c0)

Set your IP Address to your ESXi Host

![image](https://github.com/seabar24/SYS-480/assets/71162295/2d41d8d7-4da4-4889-95bc-71a5468eee36)

Add your ESXi credentials for username and password

![image](https://github.com/seabar24/SYS-480/assets/71162295/6cc56bfa-d550-483f-9569-ad1663f74f0f)

Select `Yes` for Security Alert and next for Host Summary

![image](https://github.com/seabar24/SYS-480/assets/71162295/ce90b71c-22ca-465a-955b-5f8168779843)

Select next for Assign license (we will come back to licensing at a later time)

![image](https://github.com/seabar24/SYS-480/assets/71162295/65164994-5bd2-4f01-b56a-87997de57e2f)

Select `Disabled` for Lockdown mode

![image](https://github.com/seabar24/SYS-480/assets/71162295/aa352ac0-bbee-4412-b56b-f86af1b7ee8b)

Select your Datacenter for VM Location and then Finish. Your ESXi Host is added!

![image](https://github.com/seabar24/SYS-480/assets/71162295/9999253d-4cd3-4151-b501-fd6a8919dc6c)

![image](https://github.com/seabar24/SYS-480/assets/71162295/25e49618-1314-4873-a191-39d3be0ec3bc)

## Recording

[SYS480 Milestone 3 Recording](https://drive.google.com/file/d/1Vs7F_aVIZICFbi_77R-IVEEfVJxEXWml/view?usp=sharing)