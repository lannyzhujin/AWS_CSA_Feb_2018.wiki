# EC2

![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/EC2.PNG)

## EC2 Essentials:  
 - Amazon EC2 provides scalable virtual servers in the cloud.
 - An EC2 virtual server is known as an "instance" and can be made up of different instance types and sizes.
 - The virtual servers can run different operating systems, but most commonly run a flavor of Linux or Windows. 

### Instance Configuration:
 - EC2 instances are designed to mimic traditional on-premise servers, but with the ability to be commissioned and decommissioned on-demand for easy scalability and elasticity.
 - EC2 instances are primarily comprised of the follow components:
 - Amazon Machine Image (AMI): The operating system (and other settings).
 - Instance Type: The hardware (compute power, ram, network bandwidth, etc).
 - Network interface (public, private, or elastic IP addresses).
 - Storage: The instances "hard drive" (including two options).
     - Elastic Block Store (EBS) - which is "network persistent storage"
     - Instance Store - which is "ephemeral storage" 

### Other Important EC2 Facts:
 - A security group must be assigned to an instance during the creation process.
 - Each instance must be placed into an existing VPC, availability zone and subnet.
 - Automated (bootstrapping) custom launch commands can be passed into the instance during launch via "user-data" scripts.
 - "Tags" can be used to help name and organize provisioned instances.
 - Encrypted key-pairs are used to manage login authentication.
 - There are limits on the amount of instances you can have running in a region at any particular time. 

## EC2 Purchasing Options:  

### On-Demand: 
 - On-demand purchasing allows you to choose any instance type you like and provision/terminate it at any time (on-demand).
     - Is the **most expensive** purchasing option. 
     - Is the **most flexible** purchasing option. 
     - You are only charged when the instance is **running**:
         - **Per second pricing**: Amazon Linux and Ubuntu AMIs. (60 second billing minimum)
         - **Hourly pricing**: Windows, RHEL, and any other AMIs where per second pricing is not indicated. 
     - You can provision/terminate an on-demand instance at anytime. 

### Reserved: 
 - Reserved purchasing allows you to purchase an instance for a **set time period** of one (1) or three (3) years.
     - This allows for a **significant price discount** over using on-demand.
     - You can select to pay upfront, partial upfront, no upfront.
     - Once you buy a reserved instance, you own it for the selected time period and are **responsible for the entire price** - regardless of how often you use it. 

### Spot: 
 - Spot pricing is a way for you to "**bid**" on an instance type, and only pay for and use that instance when the spot price is **equal to or below** your "bid" price.
     - This option allows Amazon to sell the use of **unused instances**, for short amounts of time, at a **substantial discount**.
     - **Spot prices fluctuate** based on supply and demand in the spot marketplace.
     - You are **charged by the minute or hour** (same AMI conditions as on-demand instances).
     - When you have an active bid, an instance is **provisioned for you when the spot price is equal to or less than you bid price**.
     - A provisioned instances **automatically terminate when the spot price is greater than your bid price**.
     - Bid on unused EC2 instances for "non production applications". 

## IP address

### Private IP Address:
 - All EC2 instances are automatically created with a PRIVATE IP address.
 - The private IP address is used for internal (inside the VPC) communication between instances. 

### Public IP Address:
 - When creating an EC2 instance, you have the option to enable (or auto-assign) a public IP address.
 - A public IP address is required if you want the EC2 instance to have direct communication with resources across the open internet.
     - i.e. If you want to directly SSH into the instance or have it directly serve web traffic.
 - Auto-assigning is based on the setting for the selected subnet that you are provisioning the instance in. 

### Elastic IP Address (EIP):
 - An EIP is a static IPv4 address designed for dynamic cloud computing.
 - An EIP is a public IPv4 address.
 - With an EIP you can attach a public IP address to an EC2 instance that was created with only a private IP address OR....
 - You can mask the failure of an instance or software by rapidly remapping the address to another instance in your account (i.e. detaching the EIP from one instance and attaching it to another).
 - Attaching an EIP to an instance will replace it's default public IP address for as long as it is attached. 

## Bootstrapping & User-Data/Meta-Data:  
### Bootstrapping:
 • Refers to a self-starting process or set of commands without external input.
 • With EC2, we can bootstrap the instance (during the creation process) with custom commands (such as installing software packages, running updates, and configuring other various settings) 

### User-Data:
 • A step/section during the EC2 instance creation process where you can include your own custom commands via a script (i.e. a bash script) 
• Here is an example of a bash script that will automate the process of updating the yum package installer, install Apache Web Server, and start the Apache service. 

` #!/bin/bash`<br>
` yum update -y`<br>
` yum install -y httpd`<br>
` service httpd start`<br>

### Viewing User-Data & Instance Meta-Data: 
 - When logged into an EC2 instance, you can view the instance user-data used during creation, or meta-data by executing one of the the following commands:
     - **curl http://169.254.169.254/latest/user-data (displays bootstrapping commands)**
     - **curl http://169.254.169.254/latest/meta-data (displays AMI, instance type, etc)**


# AMI
## Amazon Machine Images (AMIs):  
 - A preconfigured package (template) required to launch and EC2 instance; includes an:
    - operating system 
    - Software packages
    - Other required settings (root storage type & yirtualization type) 

 - Amazon Machine Images are used with Auto Scaling to quickly launch new servers on demand, and to quickly recover from disaster. 
 - You can create your own AMIs, choose from a list of free AWS/community provided AMIs, or choose one from the marketplace. 

## AMIs come in three main categories: 
 - Community AMIs: 
     - Free to use 
     - Generally with these AMIs you are just selecting the OS you want 
 - AWS Marketplace AM Is:
     - Pay to use
     - Generally comes packaged with additional, licensed software 
 - My AMIs:
     - AMIs that you create yourself 

## Virtualization
### Virtualization: 

 - Virtualization is the process of creating a "virtual" version of something rather than the actual version of that thing.
 - In AWS EC2, virtualization refers to using a "portion" of a server's computing power and storage to setup and run an operating system.
 - Virtualization for EC2 is run using the Xen Hypervisor software.
 - The maintenance of the physical AWS server and the Xen Hypervisor is handled by AWS. 

### Linux AMI Virtualization Types: 

 - HVM AM Is (Hardware Virtual Machine):
     - This virtualization type provides the ability to run an operating system directly on top of a virtual machine without any modification, as if it were run on the bare-metal hardware.
     - The Amazon EC2 host system emulates some or all of the underlying hardware that is presented to the guest.
     - Unlike PV guests, HVM guests can take advantage of hardware extensions that provide fast access to the underlying hardware on the host system. 

- PV AM Is (Paravirtual):
     - Guests can run on host hardware that does not have explicit support for virtualization, but they cannot take advantage of special hardware extensions such as enhanced networking or GPU processing.
     - Historically, PV guests had better performance than HVM guests in many cases, but because of enhancements in HVM virtualization and the availability of PV drivers for HVM AMIs, this is no longer true. 

# EC2 Instance Type
## EC2 Instance Type: 
 
 - Instances Types describe the "hardware" components that an EC2 instance will run on:
     - Compute power (processor/vCPU)
     - Memory (ram)
     - Storage Options/optimization (hard drive)
     - Network Performance (bandwidth) 

 - As an architect, it's important to use the proper instance type to handle your application's workload. 

 - There is a collection of preconfigured instance types that are grouped into families and types that you can choose from: 

TYPE | FAMILY |	Notes
-----|--------|-------
 t2 | General Purpose | "Burstable" performance instances
 m3 | General Purpose | Nice Balance
c3/c4 | Compute Optimized  | For high traffic front end fleets, web servers
d2 | Storage Optimized | For large-scale data warehouse or parallel file systems
 i2 | Storage Optimized | For large-scale data warehouse or parallel file systems
 g2 | GPU Optimized | For machine learning, high performance databases, rendering 
 p2 | GPU Optimized | For machine learning, high performance databases, rendering
r3/r4 |Memory Optimized | For databases, memcached, large deployments of enterprise applications 
xl | Memory Optimized | For databases, memcached, large deployments of enterprise applications
