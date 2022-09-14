IAM stands for Identify and access management. By default when you first get the account it is with one default which has full permission. hence it is important to protect that account by enabling the multifactor authentication.

## Policy document
* It control access in AWS by creating policies and attaching them to IAM identities or AWS resources
* A policy is treaded as object in AWS
* It is Associated with an entity or resource, defines their permissions
* AWS evaluates these policies when a principal, such as a user, makes a request
* Stored as JSON documents
* It define permissions for an action 

Example
`{
version : 2020202,
Statement:[
       {
         Effect : Allow
        Action : *`
         Resource: *`
       }
]
}`

* Allow action of everything on every resource, to whomever this policy is attached.
* Polices can be assigned to groups, users and roles. generally you will assign a policy to group and add user to group so that user inherit those permission
* user group  and polices are all created at global level and not tied to any region


### Identity-based policies
Attach managed and inline policies to IAM identities

### Resource-based policies
Attach inline policies to resources in some AWS services

### Amazon manage policies
there are default amazon provided polices

## Permanent Identify Access management
* 1 user is a physical person
* groups are define by job functions. user are added to groups
* best practice  - inherit permission from groups. Apply IAM policy to a group rather than individual
* never share user account to multiple people. one user to one person
* Assign minimum privilege's that is needed to do the job
* whiole creating the user you can define tags like which department this user belogs to, user id
* Amazon provide pre populate policy based on the job function to make your life easy
* A user by defeul has no access to do anything, hence when created need to assign to a group or assign a policy
* Access key ID and secret access key are not same as username password. These key are used for programatic access to the AWS console

## Role
IAM Roles manage who has access to your AWS resources, whereas IAM policies control their permissions.
A Role with no Policy attached to it won’t have to access any AWS resources.

## Principal
can be a IAM User, root user, application or a IAM User with a Role
Principal interact with AWS resources 
User Principal is a User, Group or Roles
Performa a specific Duty using the Role
