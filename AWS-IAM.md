IAM stands for Identify and access management. By default when you first get the account it is with one default which has full permission. hence it is important to protect that account by enabling the multifactor authentication.

## Policy document
* It control access in AWS by creating policies and attaching them to IAM identities or AWS resources
* A policy is treaded as object in AWS
* It is Associated with an entity or resource, defines their permissions
* AWS evaluates these policies when a principal, such as a user, makes a request
* Stored as JSON documents
* It define permissions for an action 

Example
`{`
`version : 2020202,`
`Statement:[`
       `{`
         `Effect : Allow`
         `Action : *`
         `Resource: *`
       `}`
`]`
`}`

### Identity-based policies
Attach managed and inline policies to IAM identities

### Resource-based policies
Attach inline policies to resources in some AWS services


