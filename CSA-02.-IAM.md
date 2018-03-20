# IAM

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


