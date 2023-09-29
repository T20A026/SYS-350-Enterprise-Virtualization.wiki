## Configuring VM Auto Start

This will guide you through configuring VM auto-starting Via a VCenter Management server 

1) First go to the Host you would like to configure auto-starting for. Select the host, go the the configure tab, and then find "VM Startup/Shutdown"
You should see a screen like the following:

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/3461a7ce-5e6a-4d4c-ae03-1152a31154b4)

Now you can click "Edit" and select each machine, and move its startup order, or set a delay. Once Completed select "OK" to save your changes

## Nested Virtualization


This guide will outline the steps required for installing an ESXI Hypervisor inside of another ESXI Hypervisor using a .OVA Template

Before you begin make sure you download the [OVA File](https://drive.google.com/file/d/1P6B_Fll_4yjWI_GsuJ_hfwbsgH91kBgi/view?usp=sharing)

In some cases, to make nested ESXI work you must go to the "Edit settings page" for the host, and under security, override "Promiscuous mode" and Forged transmits.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/54484eac-de33-41b6-9862-0f00e2dd0d4c)

1) Now that you have the OVA file downloaded start by accessing you VCenter server. Right click on the host you would like to use to hold the nested ESXI servers, and click "Deploy .OVF Template" 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/42ec3888-0b3e-4f63-8ac7-0af7f6fd1871)

2) Now here you could either provide a download link for your OVA file, as this guide will work for deploying other OVA based VM's but here we will select "Local File" and browse for the file. 

3) After clicking Next, now we must name the VM, and select the folder for the VM, where it will be located on the VCenter Server. 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/8cb0c863-cbd2-4497-8d07-62fad87225a2)

4) By clicking next we then must choose the ESXI Host the VM will be hosted on, here I used "192.168.7.14".

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/99a85373-d002-4409-bc05-eb5078761eea)

5) Next we will review the settings it has pre-configured, if any click next, Then accept the EULA, and then select a storage resource:

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/7634fcb1-1257-4a73-90f8-1f9a88437f9b)

**Make sure to use "Thin Provision" or you will be wasting lots of space on your data stores**

6) Now select the network it will use to access the internet, here 'VM Network' is selected:

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/e0698f4b-ae45-4768-85ac-74048819fc0b)

7) Finally make any final configuration changes, such as networking, Software VLAN's and DNS servers, finishing the deployment. 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/c77dcad8-30a8-4adc-baf3-f75a06ade9c0)

Now you can deploy the new server, and configure following my guide for [ESXI Setup](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/wiki/Week-1,-ESXI-Settup#esxi-configuration)

## VM Creation, and Template Creation

### VM Creation

This Guide will outline, the configuration of Linux VM's for conversion and deployment as VM Templates for VMWare. This guide will also assume you have the source .iso files for the distribution of choose, and will follow setting up Ubuntu. 

1) Create a new VM by right clicking on the host you are going to host the VM on in VCenter, and select "New Virtual Machine". This will bring a configuration wizard like the following:

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/0ee83707-b039-41bc-809f-d2286e6ebe60)

2) Select "New Virtual Machine" and click next. Here name the VM, and select the logical path for it.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/1cb50a10-fd9c-417c-9f5b-c995c11f9e38)

3) Now pick the ESXi host for the system, and click next, heeding any warnings in the compatibility check window. 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/4bdd64d4-04f5-467b-bbec-ea4be318485b)

4) Now select as datastore the VM's logical disk will be stored on

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/764ad13f-eecd-41b3-8fb9-7a001262d48b)

5) Now select a compatibility, usually you will leave it to the default, but in some cases where you need the VM to work on an older ESXI box then the one you are making it on you must pick that version of ESXI from the drop down.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/f3c41f1c-4457-49a0-82df-9356877a5d81)

6) Now select a new Guest OS be picking the OS type, and the Version. Here I used Ubuntu

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/fc1cbd2b-d511-4d28-958d-e4a59dd6c5a2)

7) After clicking next, you will be greeted with the hardware page for the VM. You may configure the provisioned resources for the VM here, and these can be changed later, barring shrinking the VM disk. The defaults are usually a safe pick, for server variants of windows, and Linux.

Make sure you drop down the settings for the VM disk, and click select "Thin provision" 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/2344f075-a5bb-47ed-8263-273e37fdbc9d)

And make sure yo mount you bootable .iso file as a "Datastore ISO File" and select the correct bootable from the file.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/9eefa5dc-de68-45c1-829c-1f074bb4c41b)

8) Finally click "Next", review your settings, and finalize the creation. 

### Template Creation

1) Now that your VM has be created power it on, and follow standard install instructions, creating a user account to be used as a eployer account for you VM Templates. 

2) Now once installed make sure that "open-vm-tools" and perl are installed on the VM or VCenter wont be able to apply costume settings when deploying the template. Once both packages are installed, **reboot** the system, and **then shut down** to a cold state.

3) Now right click on the VM and click "Template" and "Convert to Template"

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/c7d57b5b-acc9-4eec-97b8-99e32b03125d)

4) Once the VM has been made into a template, we are going to create a baseline settings for it. To do this open the VCenter menu using the three "Pancakes" at the top left, and select "Policies and Profiles"

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/dab54358-3c97-493d-87ac-c4f78bd751a2)

5) Now select "VM Customization Specifications" and click "new"

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/027d6c59-1613-4740-a0bf-5738501a696f)

6) Now Follow the wizard, and configure a name for the customization, and select a guest OS type

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/d4ebac27-f85d-45a6-b70b-eb398b49c538)

7) Then set a "Computer name" manually, or select "Enter a name in the Clone/Deploy Wizard" To allow you to set when deploying (recommended) 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/d9a2ec15-eb3b-4a2b-85e5-9aff54aca922)

8) Click next, and select a time zone, here Easter US was set:

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/0b0a8bbd-07e7-4531-9b3f-244f795c4baf)

9) The next section allows you to enter a bash script to install custom packages and systems at deployment. If not needed, you can leave the default

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/881339ba-1535-470f-96db-a0c72852c7f1)

10) The next section allows you to configure a Network for the Customization, Leaving it at the standard setting, leave it with the same settings as the template VM uses when converted to a Template.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/76192289-e2ba-46ab-830b-b13598f2979f)

11) Finally configure DNS settings for the Host system, review settings, and finish.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/d6cc0d43-5ad1-4cc6-a5e4-5407528369d0)

### Deploying from template

Now that we have made a template VM, and a Customization Script, we can deploy a new VM to out ESXI Host with it.

1) First right click the Host, and select "New Virtual Machine" (Note from .OVA Template). You will be greeted with the New VM Wizard, here select 'Deploy from Template'

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/7966aef6-3753-40c7-a530-5fccd2d154c0)

2) Here select "VM Templates" and find the template in the ESXI host selection

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/f9d88797-2018-420b-a793-cc6b0fb798cd)

3) Click next, and give the VM a name, and logical location in VCenter

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/c644553c-9590-44ea-bff7-9450802b7364)

4) Click next, and select a ESXi Host, the Storage, just like when we made our VM for the template

5) Now click next, and select 'Customize the operating system'

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/0d361b1a-3985-463f-b419-fa2daf65725f)

6) Click next, and then select the customization script we made.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/e4f3fb42-682f-4754-a720-572d1807a5af)

7) Finally click next, double check settings, and the click finish.

**Note: This may take some time based on the settings to be configured, and the scripts run. Additionally the VM may reboot once or twice to apply settings**


Now you have Created a VM, Prepped it for Templatization, Converted to a template, Created a customization script, and deployed a customized VM to your Environment.




