IAM stands for Identify and access management. By default when you first get the account it is with one default which has full permission. hence it is important to protect that account by enabling the multifactor authentication.

## policy document
Control access in AWS by creating policies and attaching them to IAM identities or AWS resources
A policy is an object
associated with an entity or resource, defines their permissions
 AWS evaluates these policies when a principal, such as a user, makes a request
JSON documents

define permissions for an action

### Identity-based policies
attach managed and inline policies to IAM identities

### Resource-based policies
attach inline policies to resources in some AWS services
