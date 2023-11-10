# Openstack Usage

This short guide will outline the usage of some simple commands for openstack/microstack. This includes service usage, dashboard settings, and more.

## Services

### To Check running services

```microstack.openstack catalog list```

**Output Example:**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/716e55d3-01f1-4e0f-acc6-0218d563ef60)

***

### List Microstack users

```microstack.openstack user list```

**Output Example**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/97482759-f962-436e-b8cc-7f9ba4518d3c)

***

### List available images

``microstack.openstack image list```

**Example Output:**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/3f674897-47b0-4482-af51-f769622729d6)

***

### List system networks

```microstack.openstack network list```

**Example Output**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/d25c28fb-e3d6-42c6-bf8c-cd3eee8c237b)

***

### List Hypervisor hosts

```microstack.openstack hypervisor list```

**Example Output**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/d99ede67-6f82-40d8-a871-adbdb4399625)

## Dashboard Settings

### Configuring themes

Themes can be changed in the login menu from the webpage.

**Example:**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/8c697376-a6d7-4117-936e-8b7e81b8a871)

***

### Changing User Password:

The User password for the Openstack dashboard can be changed if know, by going to Settings > Change Password.

**Example**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/2b55c130-8fe6-4ce6-bad8-69ae8bfd50e1)

If the Password is not known, it can be retrieved from the CLI on the host:

```sudo snap get microstack config.credentials.keystone-password```

**Example Output**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/6a3ea082-9c3c-4083-bf7a-ef3d72c60c4b)

## Managing Templates

Managing templates can be done from the web dashboard, this includes managing images, and templates. 

To create an image navigate to Admin > Compute > images

Here you can list and search images available to the system

***

## Flavors

Flavors are a crucial part of your workflow with openstack, allowing you to create hardware templates to allow the quick creation of new guests

To create a new flavor, from cli run the following and replacing the resources respectively with what is needed

```microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 testflavor```

**Example Output**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/9288f917-e7ee-4ac0-882f-f25a9cd8bfd8)

***

List the flavors on the system:

```microstack.openstack flavor list```

**Example output**

![image](https://github.com/T20A026/SYS-350-Enterprise-Virtualization/assets/70958837/9e1f0bf9-c896-4aca-89ed-5f355de4472c)

This can also be managed through the flavors tab of the dashboard at Admin > Compute > Flavors. 

Here you can and remove flavors from the system dashboard

# Domain / identities


