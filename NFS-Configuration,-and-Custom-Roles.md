# NFS Configuration

In this guide we will be outlining the necessary steps to mount a Linux "NSF" File share, as a datastore in esxi, to provide more space for VM's and user files, as well as share them to all user's of the NFS.

1) First go to the ESXI Host in the Inventory section of vCenter, then right click the host you your adding the datastore to, and select "Storage" and then "Add Storage":
![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/d76f6ecf-4122-416e-8479-5910f02ea26e)

2) Next in the wizard select "NFS 3"

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/67f7b0f7-dfc0-4e44-b6f3-17cba4fec3e0)

3) Now enter the plaintext name the datastore will use in ESXi, then the file path for the store, and finally the IP of the storage server.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/bf9c0886-5478-4e65-adae-cd3ea544098e)

4) Finally select a Host, and then review the configure before accepting, and mounting the VM.

Now You can upload files, and create VM's on the NFS server as if it was a local datastore for the system. 


# Custom User Roles

This guide will be a quick overview of how to clone a permissions role, and then editing settings

1) First select the menu in the top left, and select administration, then select Roles

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/6b6c188a-cdfb-4158-a9fd-04754bbb4ace)

2) Now select the Role you want to change, click on it, then select "clone".

3) Now name the new permissions role, and then select the permissions you want the role to have, or uncheck ones you would like to remove.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/49e2a3bb-9b91-403f-ace5-a58d7aed2e46)

4) Finally save the configuration.

5) Now you can apply the role, by clicking the folder, and navigating to "permissions" 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/8fe57a91-1599-4d6c-b37d-004ce47a10c1)

6) Finally click add, and then fill out the wizard, entering the domain our using, the group of users to be assigned the permission, at a group level, and then selecting the role you just created. Make sure to propagate to children, for the permissions to be set to all folders inside the selected one.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/a583226b-ed84-46b0-bd73-de92ec5654cb)

Now you have made a custom role, and applied it to a folder.





