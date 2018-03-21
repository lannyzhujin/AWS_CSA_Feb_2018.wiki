# IAM

![](https://github.com/lannyzhujin/AWS_CSA_Feb_2018/blob/master/AWS_CSA-Associate/img/IAM.PNG)

## Users

 - **non-explicit deny rule**
 - **Best Practice** is to login and do daily work as IAM user - NOT as the root user
 - **Principle of Least Privilege**
 - Unique access credentials, DO NOT share
 - Credentials should NEVER be stored on EC2 instance
 - MFA can be on a per user bases

## Groups

 - Assign IAM policies to 1+ user at a time.

## Roles

 - IAM user in another account
 - Application code running on an EC2 instance that needs to perform actions on AWS resources
 - An AWS service that needs to act on resources in your account to provide its features
 - Users from a corporate directory who use identity federation with SAML
 - An EC2 instance can only have ONE role attached at a time.
 - You can assign a role to EC2 when creation or change it after creation.

## Policies

   Document that formally states one or more permissions

 - **Explicit Deny** always overrides an **Explicit Allow**.

      A "Deny all" policy quickly restrict ALL access

 - Pre-built policy
    - Administrator access - FULL access to ALL services
    - Power user access - Admin access except user/group management
    - Read only access

 - Policy generator

 - 1+ policy can be attached to a user / group 

 - Policy CANNOT be directly attached to AWS resource

## API Keys

## Specify a password policy as well as manage MFA requirements on a per user basis

## STS Security Token Service 
Overview  
 - **Short term**, **temporary** credentials
 - Valid for minutes ~ hours, then expire
 - When request via STS **API call**, credentials are returned with:
    - Security Token
    - An Access Key ID
    - A Secret Access Key

Benefits:
 - No distributing or embedding long-term AWS security credentials in App
 - Grant access to AWS resource without an IAM identity
 - Credentials are temp, no need to rotate or revoke 

When to use STS
 - Identity Federation:
     - Enterprise identity federation
           STS support SAML (Security Assertion Markup Language) which allow Microsoft Active Directory
     - Web identity federation (3rd party identity providers, i.e. Facebook, Google, Amazon)
 - Roles for Cross-Account Access
 - Role for Amazon EC2 (and other AWS services)

