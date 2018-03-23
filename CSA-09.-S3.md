# S3 Essentials:  
 - As AWS' main storage service, S3 can serve many purposes when designing highly available, fault tolerant, and secure application architecture. Including:
     - Bulk (basically unlimited) static object storage
     - Various storage classes to optimize cost vs. needed object availability/durability
     - Object versioning
     - Access restrictions via S3 bucket policies/permissions 
     - Object management via lifecycle policies
     - Hosting static files & websites
     - Origin for CloudFront CDN
     - File shares and backup/archiving for hybrid networks (via AWS Storage Gateway) 

## Important S3 Facts: 
 - Objects stay within an AWS region and are synced across all AZ's for extremely high availability and durability.
 - You should always create an S3 bucket in a region that makes sense to it's purpose:
     - Serving content to customers
     - Sharing Data with EC2 

## S3 Read Consistency Rules:
 - ALL regions now support read-after-write consistency for PUTS of new objects into S3.
     - Object can be immediately available after "putting" an object in S3
 - All regions use eventual consistency for PUTS overwriting existing objects and DELETES of objects. 

# S3 Buckets:  
 - Buckets are the main storage container of S3, and contain a grouping of information and have sub name spaces that are similar to folders (but yet are called folders).
 - Tags can be used to organize buckets (i.e. tag based on application the bucket belongs to). 
 - **Each bucket must have a unique name across ALL of AWS.**
 - **Bucket Limitations:**
     - Only 100 buckets can be created in an AWS account at a time.
     - Bucket ownership cannot be transferred once a bucket is created. 

# S3 Objects: 
 - Objects are static files that contain metadata information:
     - Set of name-key pairs
     - Contain information specified by the user, and AWS information such as storage type 
 - Each object must be assigned a storage type, which determines the object's availability, durability, and cost. 
 - By default, all objects are private. 
 - Objects can:
     - Be as small as 0 bytes and as large as 5 TB.
     - Have multiple versions (if versioning is enabled)
     - Be made publicly available via a URL
     - Automatically switch to a different storage class or deleted (via lifecycle policies)
     - Encrypted
     - Organized into "sub-name" spaces called folders 

## Object Encryption:
 - SSE (Server Side Encryption):
     - S3 can encrypt the object before saving it on the partitions in the data centers and decrypt it when it is downloaded
     - AES-256 
 - Or you can use your own encryption keys:
     - Considered client side encryption where you encrypt the data before upload 
 - SSL terminated endpoints for the API 

# S3 Folders:  
 - For simplicity, S3 supports the concept of "folders".
 - This is done only as a means of grouping objects.
 - Amazon S3 does this by using key-name prefixes for objects. 

**Amazon S3 has a flat structure, there is no hierarchy like you would see in a typical file system.**

# S3 Permissions:  
 - All buckets and objects are private by default - only the resource owner has access.
 - The resource owner can grant access to the resource (bucket/objects) through S3 "resource based policies" OR access can be granted through a traditional IAM user policy.
 - Resource based policies (for S3) are: 
      - **Bucket policies**
          - Are policies that are attached only to the S3 bucket (not an IAM user).
          - The permissions in the policy are applied to all objects in the bucket.
          - The policy specifies what actions are allowed or denied for a particular user of that bucket - such as:
              - Granting access to an anonymous User.
              - Who (a "principal") can execute certain actions like PUT or DELETE.
              - Restricting access based off of IP address (generally used for CDN management). 

      - **S3 access control lists**
          - Grant access to users in other AWS accounts or to the public.
          - Both buckets and objects has ACLs.
          - Object ACLs allow us to share an S3 object with the public via a URL link. 

