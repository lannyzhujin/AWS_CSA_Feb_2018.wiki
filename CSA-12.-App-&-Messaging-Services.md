# SNS
## SNS Essential
![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/SNS.PNG)

 - SNS coordinates and manages the sending and delivery of messages to specific endpoints.
 - We are able to use SNS to receive notifications when events occur in our AWS Environment.
 - SNS is integrated into many AWS services, so it is very easy to setup notifications based on events that occur in those services.
 - With CloudWatch and SNS, a full-environment monitoring solution can be created that notifies administrators of alerts, capacity issues, downtime, changes in the environment, and more!
 - This service can also be used for publishing iOS/Android app notifications, and creating automation based off of notifications. 

SNS Components:

Publisher -> Topic -> Subscription

 - Topic:
     - The group of subscriptions that you send a message to.
 - Subscription:
     - An endpoint that a message is sent.
     - Available endpoints include:
         - HTTP
         - FITTPS
         - Email
         - Email-JSON
         - SQS
         - Application, Mobile APP notifications (I0S/Android/Amazon/Microsoft)
         - Lambda
         - SMS (cellular text message)
 - Publisher:
     - The "entity" that triggers the sending of a message
     - Examples include:
         - Human
         - S3 Event
         - Cloudwatch Alarm 

# SQS
![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/SQS.PNG)
## SQS Essentials: 
 - SQS provides the ability to have hosted/highly available queues that can be be used for messages being sent between servers.
 - This allows for the creation of **distributed/decoupled** application components.
 - **SQS is used to create decoupled application environments.**
 - Messages between servers are retrieved through **polling**. 
 
### Two types of polling
 - Long Polling (1-20 seconds):
     - Allows the SQS service to wait until a message is available in a queue before sending a response, and will return all messages from all SQS services.
	 - Long polling reduces API requests (over using short polling).
 - Short Polling:
     - SQS samples a subset of servers and returns messages from just those servers.
	 - Will not return all possible messages in a poll.
	 - Increases API requests (over long polling), which increases costs. 

### Other important SQS facts
 - Each message can contain up to 256KB of text (in any format).
 - Amazon SQS offer two different types of queues:
     - **Standard Queue**: Guarantees delivery of each message at least once BUT DOES NOT guarantee the order (best effort) in which they are delivered to the queue.
	 - **First-in-first-out (FIFO) Queue**: Designed for applications where the order of operations and events is critical, or where duplicates can't be tolerated.
 - SQS is also highly available and redundant. 
 
### SQS Workflow
 - Generally a "worker" instance will "poll" a queue to retrieve waiting messages for processing.
 - Auto Scaling can be applied based off of queue size so that if a component of your application has an increase in demand, the number of worker instances can increase. 

### SQS Message:  
 - A set of instructions that will be relayed to the "worker" instances via the SNS Queue.
 - Can be up to 256KB of text (in any format).
 - Each message is guaranteed to be delivered at least once:
     - Order is not guaranteed
     - Duplicates can occur 
### SOS Oueue:  
 - An queue stores messages (for up to 14 days), that can be retrieved through "polling".
 - Queues allows components of your application to work independently of each other (decoupled environments). 

### Decoupled Architecture:  
- Tightly Coupled System:
   - A system architecture of components that are not just linked together but are also dependent upon each other.
   - If one component fails all components fail. 
- Loosely Coupled/Decoupled Systems:
   - Multiple components that can process information without being connected.
   - Components are not connected - if one fails the rest of the system can continue processing (fault tolerant/highly available). 
- AWS Services that are used for distributed/decoupled system architectures:
   - SWF (Simple Work Flow Service)
   - SQS (Simple Queue Service) 
![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/DecoupledArch.PNG)

# SWF
![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/SWF.PNG)

# API Gateway
![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/APIGateWay.PNG)