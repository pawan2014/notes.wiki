# What is OAuth2
## What is Authentication vs. Authorization
AuthN - hi who are you?
AuthZ - hi you can do only do this and this and have access to these resources

Lets take a Hotel check in analogy.
You - are the client
Hotel Front Desk - AuthZ server
Room key - access token
Room - resource

Hotel check-in - you present the Driving Lic or any other form of ID to front desk for establishing identity. you are then given the room key which tells what room access you have, which floor you can access, what other amenities you can access in hotel
Room key - has embedder information for the room to which you will have and have a time validity. You key personal information is never shared or stored in the room key. hence you are not at risk of PI information being leaked. Room key if lost can be invalidated, so that no unauthorized access can take place.

## Open ID
is a extension to oAuth2 putting structure to user profile information. It has a strictly define structured JWT. it extend OAuth2. it provide user info endpoints and used mostly with Authorization Grant type

Example, when 3rd party websites let you login using google or facebook. you are giving permission to google to let share your profile information to this 3rd party app.

## Scopes
it is a permission you have on a resource.
Scope is a mechanism in OAuth 2.0 to limit an application's access to a user's account. An application can request one or more scopes, this information is then presented to the user in the consent screen, and the access token issued to the application will be limited to the scopes granted
Users need to be able to understand what level of access they are granting to the application, and this will be presented to the user in some sort of list. When presented to the user, they need to actually understand what is going on and not get overwhelmed with information. 
Read vs write access 
Define scope to Selectively Enabling Access by Functionality, like google offers set of scopes for their various services
Scope can also be define demographics

## token
Access tokens are time bounded access keys which allows a 3rd party applications to make API requests on behalf of a you.

It represents the authorization of a specific application to access specific parts of a user’s data.

No define format, hence application never tries to understand what token represet, rather the resource server need to know what inside and say yes  or no to the access request
Access tokens must be kept confidential in transit and in storage. only application , the authorization server, and resource server should have access to token

Should be used over  used over an HTTPS connection

Token endpoint is where apps make a request to get an access token for a user

refresh token

## Grant Types
Authorization code - used with backend application
implicit or Authorization code with PKCE - mobile apps
client credentials - service accounts or service to service 
resource owner password - for legacy apps

## End Point
RFC 6479
/authorize - used for user facing, getting consent
/token - retrieve token

 


