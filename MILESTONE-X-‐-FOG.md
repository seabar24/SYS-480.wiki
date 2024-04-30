## Rocky Prep

Use the following link to get a Rocky 8 ISO file to create a new `FOG` Server off of:

[Rocky ISO Download](https://rockylinux.org/download/)

- Choose `minimal` ISOS and x86_64 Architecture

Once the download is done, upload it to your Datastore 2 on your ESXi Host for VM Creation.

![image](https://github.com/seabar24/SYS-480/assets/71162295/a63a7a54-8109-4570-b394-0fa12242aa82)

Then once that is done, go into your `Xubuntu-wan` box and create a new Base VM called `Rocky-8.base`.

- OS Family: `Linux`
- OS Version: `Rocky Linux (64-Bit)`

Customization hardware:

![image](https://github.com/seabar24/SYS-480/assets/71162295/27e5047a-87d2-4852-92ac-3db6d15f809b)

- **Make sure to add a 2nd Hard disk!**
- Thin Provisioning on both
- CD/DVD: Datastore ISO File - `Rocky-8.9-x86_64-minimal.iso`

## Fog Installation

## Image Capturing