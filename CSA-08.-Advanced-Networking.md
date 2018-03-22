# High Available & Fault Tolerant VPC Networking

## Elastic Load Balancer (ELB) Essentials:  
 - **Load balancing** (as a concept) is a common method used for distributing incoming traffic among servers.
 - An Elastic Load Balancer is an EC2 service that automates the process of distributing incoming traffic (evenly) to all the instances that are assocaited with the ELB.
 - An elastic load balancer can load balance traffic to multiple EC2 instances located across multiple availability zones.
     - This allows for highly availability and fault tolerant architecture.
 - Elastic load balancing should be paired with **Auto Scaling** to enhance high availability and fault tolerance, AND allow for automated scalability and elasticity.
 - An ELB has it's own DNS record set that allows for direct access from the open internet access. 

## Other important ELB facts:
 - When used within a VPC, and ELB can act as an **internal** load balancer and load balance to internal EC2 instances on private subnets (as often done with multi-tier applications).
 - ELBs will automatically stop serving traffic to an instance that becomes unhealthy (via health checks).
 - An ELB can help reduce compute power on an EC2 instance by allowing for an SSL certificate to be applied directly to the elastic load balancer. 

## Auto Scaling: 
 - Auto Scaling is a service (and method) provided by AWS that automates the process of increasing or decreasing the number of provisioned on-demand instances available for your application. • Auto scaling will increase or decrease the amount of instances based on chosen Cloudwatch metrics. 
 - For example: If your application's demand increases un-expectantly, auto scaling can automatically scale up (add instance) to meet the demand and terminate instances when the demand decreases. • This is known as "elasticity" in the AWS environment. 

### Auto Scaling has two main components: 
 - Launch Configuration:
     - The EC2 "template" used when the auto scaling group needs to provision an additional instance (i.e. AMI, instance type, user-data, storage, security groups, etc) 
 - Auto Scaling Group:
     - All the rules and settings that govern if/when an EC2 instance is automatically provisioned or terminated.
         - Number of MIN & MAX allows instances
         - VPC & AZs to launch instances into
         - If provisioned instances should receive traffic from a ELB
         - Scaling policies (cloudwatch metrics thresholds that trigger scaling)
         - SNS notifications (to keep you informed when scaling occurs)
 
**NOTE: For architecture to be considered highly available and fault tolerant - it MUST have and ELB serving traffic to and ASG with a MIN of two instances located in separate availability zones.**
