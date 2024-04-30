## Rocky 8 Prep

Use the following link to get a Rocky 8 ISO file to create a new `FOG` Server off of:

[Rocky ISO Download](https://rockylinux.org/download/)

- Choose `minimal` ISOS and x86_64 Architecture

Once the download is done, upload it to your Datastore 2 on your ESXi Host for VM Creation.

![image](https://github.com/seabar24/SYS-480/assets/71162295/a63a7a54-8109-4570-b394-0fa12242aa82)

Then once that is done, go into your `Xubuntu-wan` box and create a new Base VM called `Rocky-8.base`.

- OS Family: `Linux`
- OS Version: `Rocky Linux (64-Bit)`

Customization hardware:

![image](https://github.com/seabar24/SYS-480/assets/71162295/e649c988-f92c-4189-9332-da4202dd5c80)

- **Make sure to add a 2nd Hard disk!**
- Thin Provisioning on both
- CD/DVD: Datastore ISO File - `Rocky-8.9-x86_64-minimal.iso`

Once finished, power on your `Rocky-8.base` VM and go through the installation Process:

![image](https://github.com/seabar24/SYS-480/assets/71162295/296d2663-0f60-4ba2-b8cb-7fc69cc83adc)

Select English and click `Continue`:

![image](https://github.com/seabar24/SYS-480/assets/71162295/69accc6f-0e19-4d14-b113-f2b3580ad6f0)

Select `Installation Destination` and pick one of the disks for the Installation Destination:

![image](https://github.com/seabar24/SYS-480/assets/71162295/b4c4287f-5ef3-4ac0-985e-4aa355ac56e0)

> Ignore that this screenshot says 16 GB, I redid the Rocky Install and made the Hard Disks 25 GBs.

![image](https://github.com/seabar24/SYS-480/assets/71162295/29ab8d89-172b-4905-ab9e-823423341d1d)

Click `Done` and then select `User Creation` to create our `deployer` users, make them Administrator, and create a password for them to do SysPrep:

![image](https://github.com/seabar24/SYS-480/assets/71162295/d1205489-d9ae-4272-ae21-3cec3fc89586)

Once done, click `Begin Installation` and wait for the install to finish. This will take some time:

![image](https://github.com/seabar24/SYS-480/assets/71162295/98933d4e-d50c-4de0-bc8b-1a57350de835)

![image](https://github.com/seabar24/SYS-480/assets/71162295/179a7abe-d7b4-46fa-80e6-2dea7c4878df)

Once the install is done, make sure to Install VMWare Tools, OpenSSH Server and disable IPv6:

![image](https://github.com/seabar24/SYS-480/assets/71162295/43365d52-550f-4a95-bac0-760a3e0972ed)

You can use this `ubuntu-sealer.sh` as a reference for the type of SysPrep we are doing:

[ubuntu-desktop.sh](https://github.com/seabar24/SYS-480/blob/Home/ubuntu-desktop.sh)

Once installation is done, Power down the VM and set the `CD/DVD` to `Client Device` and the `Network Adapter` to 480-WAN:



## Fog Installation

## Image Capturing