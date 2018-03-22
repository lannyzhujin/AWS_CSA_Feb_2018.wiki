# High Available & Fault Tolerant VPC Networking

![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/High-Available-Fault-Tolerant-VPC.PNG)

## Elastic Load Balancer (ELB) Essentials:  
 - **Load balancing** (as a concept) is a common method used for distributing incoming traffic among servers.
 - An Elastic Load Balancer is an EC2 service that automates the process of distributing incoming traffic (evenly) to all the instances that are assocaited with the ELB.
 - An elastic load balancer can load balance traffic to multiple EC2 instances located across multiple availability zones.
     - This allows for highly availability and fault tolerant architecture.
 - Elastic load balancing should be paired with **Auto Scaling** to enhance high availability and fault tolerance, AND allow for automated scalability and elasticity.
 - An ELB has it's own DNS record set that allows for direct access from the open internet access. 
 - [Comparision of ELB products](https://amazonaws-china.com/elasticloadbalancing/details/#compare)

### Classic ELB:  
![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/Classic-ELB.PNG)
 - A "classic" elastic load balancer is designed for simple balancing of traffic to multiple EC2 instances.
 - There are no granular routing "rules" - all instances get routed to evenly, and no special routing request can be made based on specific content request from the user.
 - Classic load balancing is best used when all instances (that are being served traffic) contain the same data. 

### Application Elastic Load Balancer: 
![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/App-ELB.PNG)
 - Lay 7 load balancer
 - An "Application" elastic load balancer is designed for complex balancing of traffic to multiple EC2 instances using Content-based "rules".
 - Content-based rules (setup on the listener) can be configured using:
     - Host-based rules: Route traffic based on the host field of the HTTP header
     - Path-based rules: Route traffic based on the ULR path of the HTTP header
     - This Allows you to structure your application as smaller services, and even monitor/auto-scale based on traffic to specific "target groups".
 - Target Group - Each target group is used to route requests to one or more registered targets.
 - An Application ELB also supports ECS Containers, HTTPS, HTTP/2, WebSockets, Access Logs, Sticky Sessions, and AWS WAF (Web Application Firewall). 

### Network ELB
![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/Network-ELB.PNG)
 - Lay 4 load balancer
 - Ability to handle volatile workloads and scale to millions of requests per second.
 - Support for static IP addresses for the load balancer. You can also assign one Elastic IP address per subnet enabled for the load balancer.
 - Support for registering targets by IP address, including targets outside the VPC for the load balancer.
 - Support for routing requests to multiple applications on a single EC2 instance. You can register each instance or IP address with the same target group using multiple ports.
 - Support for containerized applications. Amazon Elastic Container Service (Amazon ECS) can select an unused port when scheduling a task and register the task with a target group using this port. This enables you to make efficient use of your clusters.
 - Support for monitoring the health of each service independently, as health checks are defined at the target group level and many Amazon CloudWatch metrics are reported at the target group level. Attaching a target group to an Auto Scaling group enables you to scale each service dynamically based on demand.

### Other important ELB facts:
 - When used within a VPC, and ELB can act as an **internal** load balancer and load balance to internal EC2 instances on private subnets (as often done with multi-tier applications).
 - ELBs will automatically stop serving traffic to an instance that becomes unhealthy (via health checks).
 - An ELB can help reduce compute power on an EC2 instance by allowing for an SSL certificate to be applied directly to the elastic load balancer. 

## Auto Scaling: 
 - Auto Scaling is a service (and method) provided by AWS that automates the process of increasing or decreasing the number of provisioned on-demand instances available for your application. • Auto scaling will increase or decrease the amount of instances based on chosen Cloudwatch metrics. 
 - For example: If your application's demand increases un-expectantly, auto scaling can automatically scale up (add instance) to meet the demand and terminate instances when the demand decreases. • This is known as "elasticity" in the AWS environment. 

### Auto Scaling has two main components: 
 - **Launch Configuration:**
     - The EC2 "template" used when the auto scaling group needs to provision an additional instance (i.e. AMI, instance type, user-data, storage, security groups, etc) 
 - **Auto Scaling Group:**
     - All the rules and settings that govern if/when an EC2 instance is automatically provisioned or terminated.
         - Number of MIN & MAX allows instances
         - VPC & AZs to launch instances into
         - If provisioned instances should receive traffic from a ELB
         - Scaling policies (cloudwatch metrics thresholds that trigger scaling)
         - SNS notifications (to keep you informed when scaling occurs)
 
**NOTE: For architecture to be considered highly available and fault tolerant - it MUST have and ELB serving traffic to and ASG with a MIN of two instances located in separate availability zones.**
