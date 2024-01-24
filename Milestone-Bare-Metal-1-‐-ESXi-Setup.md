## Installing ESXi

Using [RUFUS](https://rufus.ie/en/), we will be uploading the `VMware-VMvisor-Installer-8.0` to a USB thumbstick, and directly connecting that to our Server Rack.

Then access Super via Browser with assigned Super IP Address.

Login into iKVM to install from USB:

![image](https://github.com/seabar24/SYS-480/assets/71162295/15891a5a-0904-41f4-8307-2eb61757984e)

![image](https://github.com/seabar24/SYS-350/assets/71162295/2f43db78-8bc7-42fe-9afa-1acd32c6b77e)

Restart > Spam `F11` key > Select Smaller Drive (500 GB Drive in my case) > Wait for boot to finish.

Set Root Password *REMEMBER THIS*.

Configure Management Network and set Static IPs, Gateways, and DNS.

![image](https://github.com/seabar24/SYS-350/assets/71162295/242be3db-8149-407a-8dbb-5269a94d8875)
![image](https://github.com/seabar24/SYS-350/assets/71162295/573ea05b-9797-4b55-b53b-616011858e9e)
![image](https://github.com/seabar24/SYS-350/assets/71162295/b3792f7b-3e08-42a4-a8a2-5707ce56e1a6)

From there, travel to vSphere using `https://superX.cyber.local`.

![image](https://github.com/seabar24/SYS-350/assets/71162295/9f52a951-d41a-4895-8135-af5084c6dca5)

## Configuring Datastore
Set/Configure 2 Datastores. Make sure there are 2 devices.

![image](https://github.com/seabar24/SYS-350/assets/71162295/604d0881-c06f-4964-b844-82bf62aa157d)

*If there is trouble, try clearing partition table on other storage device so that capacity is full when using storage.

Add ISO Folder to Datastore 2 and add ISO's for pfSense and xubuntu.

![image](https://github.com/seabar24/SYS-350/assets/71162295/a5604635-38cf-4372-9b0e-a8f0f974666e)

## Setting up the Virtual Switch

Traverse to the `Networking` tab within the ESXi Host Client

![image](https://github.com/seabar24/SYS-480/assets/71162295/0c9c1bd2-8ffa-47e8-aa41-d9db346ad144)

From here, you go over to `Virtual Switch` and `Add standard virtual switch`. Then add a new switch named `480-WAN`.

![image](https://github.com/seabar24/SYS-480/assets/71162295/af83624c-33af-47de-839e-df7b7bcea71e)

Finally, go over to `Port Groups` and `Add Port Group` and name it `480-WAN` with the Virtual Switch being the same.

![image](https://github.com/seabar24/SYS-480/assets/71162295/1a770c1f-fd87-44b0-bc80-f9a43db68a08)

## PFSense Setup/Configuration

- Other, FreeBSD12 (32-bit)
- Drag ISO files from X-Drive to Datastore2 via ‘Upload’. Use the ISO file for pfsense as the CD/DVD.

![image](https://github.com/seabar24/SYS-350/assets/71162295/474fe7c8-3b1c-465e-8880-5992ad5f144c)

- **Make sure to have Network Adapters set accordingly to the the appropriate WAN and LAN interfaces**

![image](https://github.com/seabar24/SYS-480/assets/71162295/b1c1d40a-b86e-4b8d-be31-b8c5b3a5063e)

![image](https://github.com/seabar24/SYS-480/assets/71162295/0509c52b-2883-42f9-833d-a0db00d859e9)

![image](https://github.com/seabar24/SYS-480/assets/71162295/89be965f-3033-4ae7-a91d-24ac1a80ad85)

- Upstream gateway: 192.168.7.250

## MGMT Setup/Configuration

- Use xubuntu ISO from Database 2 for CD. Check X-Drive if not in Datastore 2.
- Guest OS: Linux
- Guest Version: Ubuntu (64-bit)
- Thin Provisioned Disk
- **FOR INSTALLATION SET NET ADAPTER to `VM NETWORK`, THEN SWITCH TO `480-WAN` FOR NETWORK CONFIG!**

![image](https://github.com/seabar24/SYS-480/assets/71162295/e0f06155-3728-4401-869c-5be01078ab1a)

- Power On VM can select the following:
- Install xubuntu
- Minimal Installation
- Create a new user and wait for the install to finish. Afterwards, run this [bash script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh).

Setup appropriate IP Address, Subnet Mask, Gateway (LAN of Firewall), and DNS Server.

Go to LAN Address (https://10.0.17.2/) of Firewall to continue PFSense setup through Wizard.

- Set Hostname of PFSense to pfsuperX where X is Super #.
- Domain: yourname.local
- Primary DNS Server: 192.168.4.4
- Secondary DNS Server: 192.168.4.5
- Uncheck Unblock RFC1918 Private Networks
- Secure Admin Password, and then Finish

## Recording

[SYS480 Milestone 1 Recording](https://drive.google.com/file/d/1aUsek3AlKO874MG5FLaSQkQLtesKj92p/view?usp=sharing)
