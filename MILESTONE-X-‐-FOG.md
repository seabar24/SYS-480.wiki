# Rocky 8 Prep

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

or run the following commands:
```
# Installing OpenSSH
sudo yum update
sudo yum install -y openssh-server
sudo systemctl start sshd
sudo systemctl enable sshd
ssh-keygen -t rsa -b 4096
# Disabling IPv6
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
```

Once that's done, Power down the VM and set the `CD/DVD` to `Client Device` and the `Network Adapter` to 480-WAN:

![image](https://github.com/seabar24/SYS-480/assets/71162295/85404535-0426-4bea-9b93-45622724df52)

And finally create a new snapshot called `Base`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/78997320-a325-43de-bae4-cd11e10cf59c)

# Fog Installation
## Cloned VM Creation
For FOG Installation, create a Full Clone of the newly made `Rocky-8.base` VM and call it `FOG`.

Use the `480-utils` script to create the Full Clone and then Power it On.

## DC1

Make sure to add `A` and `PTR` Records for NS Lookup on the Fog Server:

![image](https://github.com/seabar24/SYS-480/assets/71162295/835b8c60-55f3-4cfb-87f0-c8b4c49d0c7f)

![image](https://github.com/seabar24/SYS-480/assets/71162295/109cc374-4dea-40b3-a3a2-2e87fc9fbe2b)

Then manually set the IP Address to `10.0.17.5`, create sudo user for `fog`, and set the hostname to `fog`.

```
sudo nmtui
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/1f21c5b1-e0ce-45a6-ab2d-c70e8ce77155)

`Set Hostname`

![image](https://github.com/seabar24/SYS-480/assets/71162295/d3966386-1d87-4014-bda7-0128f49fcda7)

Adding the `fog` sudo user:

```
sudo useradd <username>
sudo passwd
sudo usermod -aG wheel <username>
```

## File System Mounting

Login in as root on `fog` and check your disks using `fdisk -l`. Take note of the partitioned disk with our OS running off it, and the second hard disk that is unpartitioned. 

`/dev/sda` being the Partitioned disk.

`/dev/sdb` being the unpartitioned disk.

![image](https://github.com/seabar24/SYS-480/assets/71162295/0353c070-df6c-4024-9a77-b923fca5877c)

We will mount our `/dev/sdb` and make a new partition using `fdisk /dev/sdb`. Select the defaults when creating the new partition:

![image](https://github.com/seabar24/SYS-480/assets/71162295/20214085-de7f-46e7-ab05-42f8c279552e)

Then type `w` to write the partition to the disk:

![image](https://github.com/seabar24/SYS-480/assets/71162295/8b706b0b-ce60-41f0-adbe-5392bf9fe359)

Doing another `fdisk -l` we can see a new partition called `/dev/sdb1`. This is a raw partition that has not been formatted to the file system. 

![image](https://github.com/seabar24/SYS-480/assets/71162295/c1eaad6a-db0b-4c2f-9cb1-42711472fd3f)

We will be creating a ext4 file system on this raw partition with the following commands:
```
mkfs.ext4 /dev/sdb1
```

![image](https://github.com/seabar24/SYS-480/assets/71162295/466f2215-f581-4f18-879f-7cd629dcfb6d)

Now we are going to mount the filesystem in a way that will mount it every time we boot up the system.

Make a new directory called `images`:
```
mkdir /images
```

Then edit the file called `fstab` in `/etc/fstab/` according to the screenshot below:

![image](https://github.com/seabar24/SYS-480/assets/71162295/e07a420e-ca24-4429-9407-189eb2ee7176)

Save and exit that file. Then run the command:
```
mount -a
```

If prompted, make sure to run the command `systemctl daemon-reload` to make sure the file system is booted when restarted.

We can see if fstab worked by looking in the `/images` directory and seeing this:

![image](https://github.com/seabar24/SYS-480/assets/71162295/5e300971-3df4-4893-8568-962b7142e21a)

Then do a reboot of your `fog` server.

## FOG Installation
From here, we are going to do a git pull of the `fogproject` from github using the following commands:
```
yum install git
git clone https://github.com/FOGProject/fogproject.git
```

SELinux does not like the `fogproject`, so we need to set SELinux to be permissive or off. As well as set the correct services through the Firewall for fog to work correctly.

First, traverse over to `~/fogproject/bin/` and run the install script called `installfog.sh`. We are going to go step-by-step to disable SELinux and enable to correct services for fog to work during the install.

![image](https://github.com/seabar24/SYS-480/assets/71162295/c3d3260b-a250-4101-9f50-1ba315353678)

Set `Y` for setting SELinux to pervassive:

![image](https://github.com/seabar24/SYS-480/assets/71162295/25a944db-5b4e-499f-a9bb-62591a813226)

Select `N` for disabling the local firewall:

![image](https://github.com/seabar24/SYS-480/assets/71162295/f73febdf-ce7a-4863-bcf2-fbbdebe78c31)

Select `Redhat Based Linux (Redhat, Alma, Rocky, CentOS, Mageia)` for the version of Linux:

![image](https://github.com/seabar24/SYS-480/assets/71162295/2f6e3eae-445f-4851-bfdf-0d8d032dbf0a)

Select `Normal` Installation for FOG Server:

![image](https://github.com/seabar24/SYS-480/assets/71162295/74f0b530-802d-4e19-b898-9fdd27fc6bb1)

Select `N` for the DHCP Options and `y` for HTTPS Option for FOG. And also keep the hostname given earlier:

![image](https://github.com/seabar24/SYS-480/assets/71162295/b936ff55-76cb-41b2-bb2e-cbce0e269368)

![image](https://github.com/seabar24/SYS-480/assets/71162295/00da4393-cbf4-4e2b-b7a6-6d386c2c4f81)

Once you get to this screen and confirm the settings are correct, select `Y` to continue. This will take some time to complete.

![image](https://github.com/seabar24/SYS-480/assets/71162295/6f89f2c0-8f7d-46e4-920b-c9b5a022c264)

After a little bit, you will be met with setting a password for the new database. **Remember this password**.

![image](https://github.com/seabar24/SYS-480/assets/71162295/eb15d426-8496-4592-b398-c8267f907511)

The install will be finished once you get to the screen:

![image](https://github.com/seabar24/SYS-480/assets/71162295/084b63d9-fdc8-4427-9b93-98b70d033815)

## Firewall Setup

Before going to the link in the install, access the fog server via SSH and set the `firewall-cmd` to following settings:

![image](https://github.com/seabar24/SYS-480/assets/71162295/751b8a23-4319-4f0b-a29d-bd9344a68e23)

- Make sure to add them using `--permanent`
- Make sure to do a `firewall-cmd --reload`

For the `/images` directory, we are going to modify the permissions so that `root` is the owner, `fogproject` is the group owner, and the permissions are `drwxrwxr-x`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/ea2a1949-d5e6-48b0-8aeb-e390b01d4672)

- chown root:fogproject
- chmod 775

Now that permissions and services are setup, traverse to the fog installation page in the `Xubuntu-wan` browser at `https://10.0.17.5/fog/management`:

![image](https://github.com/seabar24/SYS-480/assets/71162295/3757da65-e9cd-4365-a3c7-846a834b657c)

Click to do the Installation:

![image](https://github.com/seabar24/SYS-480/assets/71162295/5483083a-d163-494f-b98c-e3491e35ab4c)

Then click `Enter` on the Fog Server to continue. This part will take awhile:

![image](https://github.com/seabar24/SYS-480/assets/71162295/bd464ccc-0ad0-4df5-a4ec-7e7d30d50456)

Once done, you will get your default `fog` login/password, sign into the `https://10.0.17.5/fog/management` page from here:

![image](https://github.com/seabar24/SYS-480/assets/71162295/d4452a98-328b-4827-b90d-e61c74cc7228)

![image](https://github.com/seabar24/SYS-480/assets/71162295/ec75cf33-1ad9-4f8a-b982-17ccea1be12d)

![image](https://github.com/seabar24/SYS-480/assets/71162295/25bd22c2-8d78-4bc6-905d-9321c545c810)

# Image Capturing

## Pre-Setup

Before starting Image Captures, we need to add a couple of rules to our DHCP Server on DC1.

In `Scope Options`, select the following for our `fog` server:

![image](https://github.com/seabar24/SYS-480/assets/71162295/1e4b0383-e2f0-42d6-8b4a-91f3c0506de2)

![image](https://github.com/seabar24/SYS-480/assets/71162295/fd5eefc4-0adb-41ff-8dc4-b0822253b699)

**IF YOUR XUBUNTU-CAPTURE-TARGET** IS UNABLE TO BOOT TO BIOS IN THE NEXT COMING STEPS. (LIKE MINES DID). THEN SET THE `067 Bootfile Name` STRING VALUE TO `ipxe.efi` INSTEAD OF `undionly.kpxe`!!!!!!!!

![image](https://github.com/seabar24/SYS-480/assets/71162295/c994281a-e617-413d-8716-172c26c5595b)

Select `Apply` & `Ok` to save those settings.

## Setup

For this portion, we are going to take our `Base` Snapshot under our `Xubuntu-wan` VM when we set it up and make an Image Capture of it to become an actual VM and put it under our `BaseVM` folder.

First, use the `480-utils` script to create Full Clone VM of `Xubuntu-wan`. Name the new clone `xubuntu-20.04-base`.

Then use the script again to create a clone from `xubuntu-20.04-base` and call it `xubuntu-capture-target`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/77e74723-5cd3-4c5a-b928-a6f504a61862)

In the FOG Dashboard, go over to `Images` > `Create New Image`:

![image](https://github.com/seabar24/SYS-480/assets/71162295/afa60d85-7151-4f5d-9025-7175ae47dd4a)

Then configure the image settings to the following:

![image](https://github.com/seabar24/SYS-480/assets/71162295/b75bffad-1ec4-497a-b65f-5e52c68ab787)

- Image Name: `xubuntu-20.04`
- Operating System: `Linux - (50)`
- Image Path: `/images/xubuntu-20.04`
- Image Type: `Multiple Partition Image - Single Disk (Note Resizable) - (2)`

Then click `Add` to add the Image:

![image](https://github.com/seabar24/SYS-480/assets/71162295/7c3d1d46-0b31-48ac-8ed1-0cd9fe78919c)

Then within the `List All Images` tab we can see the Image that we just created:

![image](https://github.com/seabar24/SYS-480/assets/71162295/bc0ca55b-2549-4bcd-ad6a-4262ecd779ad)

Boot up `xubuntu-target-capture` and select the following Boot Option:

![image](https://github.com/seabar24/SYS-480/assets/71162295/7476f624-7ebf-4373-9534-c7058a363f41)

Change the Boot Order so that it will Boot to the `EFI Network`. From here, the PXE will grab it and set it up for FOG Imaging. **MAKE SURE THAT YOUR BOOT OPTION HAS THE SECURE BOOT UNCHECKED!! THIS CAUSED ME A HEADACHE FOR AN HOUR!!!**

![image](https://github.com/seabar24/SYS-480/assets/71162295/417973a0-6ae2-4f4e-9461-207d4e0ea12c)


![image](https://github.com/seabar24/SYS-480/assets/71162295/dd1bedc8-7745-4a53-81e6-41719f6671dd)

![image](https://github.com/seabar24/SYS-480/assets/71162295/6092bf4d-860f-4e0a-88a2-224624beb7b3)

Choose `Quick Registration and Inventory` and wait until the install is fully complete! Once it goes through it and trys to boot up from `EFI Network` again, you can power it off and move over to FOG to see the image from `Hosts`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/5dcc18c7-9d37-4b0e-b57a-002b41e0794f)

On the Hosts Menu, we are going to select the `Capture` task and pick our `Xubuntu-20.04` as the `Host Image`:

![image](https://github.com/seabar24/SYS-480/assets/71162295/6d950368-9934-4273-9d2a-2abc3169d3fa)

![image](https://github.com/seabar24/SYS-480/assets/71162295/7b9d7c5d-83f7-4b47-84a9-5928d9ced5e8)

![image](https://github.com/seabar24/SYS-480/assets/71162295/c8c6764d-6bb7-4084-9a8a-c24d07665f7d)

 Go over to tasks to make sure that the Capture Task is running. If not, go over to `List All Hosts` and click on the `Capture` button again to run the task:

![image](https://github.com/seabar24/SYS-480/assets/71162295/bfc58638-b18f-41db-9d75-b7d3390398ea)

![image](https://github.com/seabar24/SYS-480/assets/71162295/f5be3618-e697-40ab-949d-4ec368b33b83)

Boot up `xubuntu-target-capture` again and make sure to boot to the `EFI Network` again so that the Image Capture will take place. This will take a little while.

![image](https://github.com/seabar24/SYS-480/assets/71162295/aa720891-fa1c-4388-990f-e750c8bd3ab9)

Once the Image Capture is complete, we can see that it is changes within the `Images` tab on FOG:

![image](https://github.com/seabar24/SYS-480/assets/71162295/46000a05-d4f0-4917-ad92-c55f3411b2ff)

## Deploy VM from Image

Create a new VM called `Xubuntu-deploy`. 

- CPU: 1 GB
- Memory: 2 GB
- Hard Disk: 31 GB, Thin Provisioned

Once booted up, it should boot according to the `EFI Network` Boot, but if not do a quick `sudo systemctl reboot --firmware-setup` and boot it via `EFI Network`.

Once in the FOG Project page, we are going to select `Deploy Image`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/46229920-2b43-47db-baac-a840942a620e)

Log in with your fog credentials:

![image](https://github.com/seabar24/SYS-480/assets/71162295/2837f2a7-f4dc-46cc-b18a-4c3e00a80bc0)

Select our `Xubuntu-20.04` and wait for the Deployment to complete.

![image](https://github.com/seabar24/SYS-480/assets/71162295/b37618dd-6dce-447c-9a18-1c3fae48081b)

![image](https://github.com/seabar24/SYS-480/assets/71162295/d61dda59-cf28-46a5-89e8-656ddc6fe71b) 

Once it's complete, we can then login in to our newly deployed xubuntu VM!

![image](https://github.com/seabar24/SYS-480/assets/71162295/ac1cf01f-b348-49a9-ac4e-6f80a78c83e7)
