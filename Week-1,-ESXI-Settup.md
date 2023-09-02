## ESXI Configuration

This is a quick install guide written for ESXI 8.0. 

1) First install ESXI using a bootable media, following the standard install prompts, and configure a custom password, which will be used for web access.

2) Install ESXI on the smaller of the two drives, as we are going to be using the larger as the datastore for VM Disk's, and the smaller for ESXI itself and ISO files.

3) After ESXI is installed, and started up to the main screen, Press "F2" to access basic systems settings, this will require you to input your password, you set at install. Then select management network settings and configure them as following:

Device IP: 192.168.7.14
Subnet Address: 255.255.255.0
Gateway: 192.168.7.250
DNS Servers: 192.168.4.4, 192.168.4.5
Hostname: System4.cyber.local

4) After this you should be able to access the ESXI web interface, via the devices IP "192.168.7.14" or system4.cyber.local

5) Next Select the "Storage" tab on on the dashboard. Now you can rename the first datastore, and also can mount and format other drives as datastores. We configured two datastores:
```
datastore1-super4

datastore2-super4
```
Datastore 2 holds the ESXI install, and we have added a directory for holding out ISO files for VM's

6) Now we are configuring out Internal virtual network switch "350-Internal". 

First enter the network tab, from the left side of the screen simaler to the datastore tab.

Next click the "vswitch" section on the top of the menu

Now create a new switch from the options right below, and create a new switch named 350-Internal

Next go to the tool bar above, and select port-groups, select new port-group, and then associate it with the new internal network

Now out ESXI environment is configured.

## PFSense Configuration

