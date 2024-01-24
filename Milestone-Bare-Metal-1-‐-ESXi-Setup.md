## Installing ESXi

Begin by installing USB Thumbstick and RJ45 cable into correct Super on Server Rack.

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
## PFSense Setup/Configuration

![image](https://github.com/seabar24/SYS-350/assets/71162295/474fe7c8-3b1c-465e-8880-5992ad5f144c)
![image](https://github.com/seabar24/SYS-350/assets/71162295/6f085c16-91a9-4669-a83e-6880818d1221)

- Other, FreeBSD12 (32-bit)
- Datastore ISO file should be pfsense iso from Datastore 2 ISO Folder.
- Power on VM and setup firewall accordingly:

![image](https://github.com/seabar24/SYS-350/assets/71162295/6e528fa2-320c-46dc-b610-45558513c390)

## MGMT Setup/Configuration

- Use xubuntu ISO from Database 2 for CD.
- Red Hat Enterprise Linux 7 (64-bit) for Guest OS.
- Thin Provisioned Disk
- **FOR INSTALLATION SET NET ADAPTER to `VM NETWORK`, THEN SWITCH TO `350-INTERNAL` FOR NETWORK CONFIG!**

![image](https://github.com/seabar24/SYS-350/assets/71162295/d479e91d-4335-4967-98e2-f63c773bf96e)

Setup appropriate IP Address, Subnet Mask, Gateway (LAN of Firewall), and DNS Server.

Go to LAN Address of Firewall to continue PFSense setup through Wizard.

- Set Hostname of PFSense to `pfX` where X is Super #.
- Domain: `yourname.local`
- Primary DNS Server: Same as mgmt1 DNS Server.
- Uncheck Unblock RFC1918 Private Networks
- Secure Admin Password, and then Finish
