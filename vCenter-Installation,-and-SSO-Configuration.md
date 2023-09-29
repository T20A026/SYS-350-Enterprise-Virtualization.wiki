## vCenter Installation

### vCenter Stage 1

vCenter is a powerfull tool, and is critical in its role of clustering ESXi hosts, from VMware into one group allowing central management, SSO, permissions control, backups, and migrations along with much more functionality from a single web portal.

Before installing vCenter you will need to have your vCenter .iso file, or disk mounted to the system you use for management, on the same network as the device. Additionally you will want to make any DNS records you plan on using.

1) First Verify connection, and resolution to your AD controller, by pining it by name, and IP to verify it is working properly.

2) Now open the VSCA .iso directory, via cli, from your management device, and enter the /media/vsca-ui-installer/ directory, then move to the folder based on your guest OS. 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/9d0161d5-af37-429a-b2ae-ca24619db5a5)

3) Now run the "Installer" file in that directory, to launch the Ui vCenter installer, where you will be greeted with this window.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/57c8cb4f-c946-4948-ac87-9e7c78d6e486)

4) Click Install, Then next, Then accept the the EULA

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/2884ebbb-899a-404e-95f0-0cc0afecfd82)

5) Once you reach the following page, enter the FQDN or IP of the ESXI server, then the login credentials for it, and click "Next", and Accept the Certificate warning. This is warning the user that the ESXI host selected is using a self signed cert. This is not an issue in most environments, but should be addressed for large production environments. 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/03431db8-39f0-4406-aa8f-295d688a2f38)

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/b33629a6-42fd-451c-9ca3-251ae30d42fe)

5) Once those settings are validated, and the ESXI system has been connected to the installer, then you must configure a VM name, and root password for the vCenter "Vm", as it will act on the ESXI host. 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/7d3e661e-d189-4052-8923-962ed08802f8)

6) Next Pick the size of the deployment, this is entirely up to the size of the environment, and the resources available. Here I picked "Small".

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/608d7500-501c-4ac7-9079-0de924e01888)

7) Then you must pick the datastore, on the host esxi server, that will hold the vCenter VM

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/0f91bc22-1f33-40ff-a226-16a1976628fc)

8) Finally configure the network settings to be used by the vCenter instance. Here I used a reserved address for the server, the gateway was my PFSense router IP, and the DNS server was my Domain Controller.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/85dbb624-1449-4244-ab62-d7f5288ba7f2)

9) Click next, to review your settings, and then finish to install vCenter, and complete Stage 1. This will take some time

### Stage 2, ESXI Configuration 

Now that the server has been provisioned we must complete setup.

1) First we will be greeted by that original start page for the UI. Stage 2 will no longer be greyed out, and Stage one should have a green check indicating completion. Click Next

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/b70056e1-c2bb-4168-aab6-f1c5b0355adf)

2) Configure the NTP server settings to be used for the vCenter server. I recommend configuring a server, and not using system time, to prevent desync issues between ESXI Host's, vCenter, and the AD Controller once SSO is enabled. I used pool.ntp.org

3) Next use "Create a new SSO domain" for now to create a local domain, so that we can have multiple accounts, even if SSO stops working.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/c80d9d99-a89a-4381-9d50-5651e0914934)

4) Finally decline the CEIP setup, and make sure to uncheck the CEIP box;

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/630ae572-da5a-4552-aaca-f23d32c50e79)

5) Finally Verify your settings, and hit finish, again this will take some time.

### Stage 3, Adding Licensing, and Hosts

Here we now have a completed vCenter install, and we are going to add our ESXI host, and add our licensing information

1) Connect the the vcenter server using the IP set in Stage 1, or a FQDN set on the AD server, and click Launch Vsphere Client.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/1e765081-030d-4d26-a7bb-34d56c0b20d8)

2) Sign in with the "administrator@vsphere.local" account created in stage 2 of the vCenter installation. After that you will be greeted with the dashboard.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/3291bc04-fd1c-4c29-ba5d-3540e7de12c1)

3) Now add your license by going to the 3 bars at the top left, Then click "administration"

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/4f664eb0-8fae-4f01-b6d7-b331301acd33)

4) Now on the left, click "Licenses" 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/c48cd0a8-9921-46a5-8ef9-3d5138e8e9fa)

5) Now click add, and enter each license key, one per line, then click next, set names, and then apply them.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/8aef5039-25ac-4b08-81b7-711f69187638)

6) Finally go to the assets tab, and apply the vCenter license.

7) Now we are going to add out host. To do this first we must go to our menu in the top left, then right click the vCenter domain, the New data center, and name it. Here i used SYS350

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/5d1823d8-3185-4f80-a351-0224b2cfc463)

8) Once the data-center is created, now we will right click it and select "add Host"

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/4224fef8-744d-4937-b057-ae8730bccc98)

9) Now enter the IP or FQDN of the device. *Note: This IP/Name will dictate the name of the host in the inventory tab, and cannot be changed without orphaning and rejoining the host*

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/fe5f3021-45b4-4897-9d94-790fa72bab9e)

10) Click next, and enter the login information for the host, and click next

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/415050eb-5882-462f-8709-9c6294a65d72)

11) Now accept the Security alert, and click next, then next again for host settings.

12) Then assign a ESXI License, and click Next

13) Leave lock down disabled, then select your new cluster for the location, and then click Complete.\

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/4208cec0-2c75-430e-8991-71ef11bfd940)

14) Now your host is joined to vCenter, and you should see it, and any VM's it was hosting on the left panel, under the data center. 

## SSO Configuration

Here we will connect our domain, to the vCenter server, to allow Domain admins to access the vCenter environment accordingly. 

1) First go to the menu at the top left again, and then click administration, then under "Single Sign On" select configuration

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/91c6c59c-f4f7-490a-9d14-5959ef7a59d2)

2) Then select "Active Directory Domain" 

![ima![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/65ba7513-99a9-43c9-9382-7d997a49eaba)

3) Then click "join AD" and enter your domains information, including the credentials of a domain admin. once this in completed you must reboot vCenter

4) To reboot vCenter, login to the vCenter management page via "https://domainname.local:5480" Then enter your administrator@vsphere.local credentials. After login you will be greeted with the vCenter dash panel

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/3c5ef6b7-36f9-4ee7-9213-924d4a2ab914)

5) Next at the top right, click "Actions" and then reboot. This will take some time, and this dash will recover before the main login will.

6) After the reboot, login to the VSphere client page, not the dashboard, and go to the SSO Users and Groups page

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/ab7a5c70-c996-412d-94ce-73a745973257)

7) Now navigate to "Groups", then click "Administrators" 

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/be989d25-e5d7-41e0-bede-7f18326059fb)

8) Now click "Add Members", switch the domain to your newly joined domain, and search "Domain Admins" adding it to the box below. Then click Save.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/e66b53d2-cde2-45c6-bf47-110d459d1167)

9) Finally to make the domain you selected the default choice, click on "Identity Sources" then your domain entry, and click "Set as Default". This will make you only have to use the domain user's logon name, not the full domain string.

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/ffc208e2-dcab-4937-8878-bd0bc212df3f)

Now we are complete, you can logout of your administrator@vsphere.local user and log in using your domain admin account. 
