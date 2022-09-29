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
### JWT (JSON Web Token)
JSON Web Token (JWT) is an open standard ([RFC 7519](https://tools.ietf.org/html/rfc7519)) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object

JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair

JSON Web Tokens used for Authorization and Information Exchange. SSO uses JWT

Header ,  Payload , Signature seprated with dot

Header tells about type JWT, and the signing algorithm being used, such as HMAC SHA256 or RSA.

Payload contains the claim. those can be registered, public, and private claims. common fields are iss (issuer), exp (expiration time), sub (subject), aud

Signature is encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.  signature is used to verify the message wasn't changed along the way, and, in the case of tokens signed with a private key, it can also verify that the sender of the JWT is who it says it is

Whenever the user wants to access a protected route or resource, the user agent should send the JWT, typically in the Authorization header using the Bearer schema
`Authorization: Bearer <token>`
Authorization header, and if it's present, the user will be allowed to access protected resources
Should not be grater in size than 8 KB in headers.



## Grant Types
### Authorization code - used with backend application
### Implicit or Authorization code with PKCE - mobile apps

### Client credentials
It never act on behalf of user rather on its own
Service accounts or service to service 

while sending the request from CURL to get the token, send the below
grant_type=client_credentials
client_id=
client_secret
scope=

### Resource owner password - for legacy apps

## End Point
RFC 6479
/authorize - used for user facing, getting consent
/token - retrieve token


# Okta

## API Management
API Access Management allows you to build custom authorization servers in Okta, which can be used to protect your own API endpoints


## Type 1 - Org authorization server
built-in authorization server
base URL is like https://${yourOktaOrg}

Per OKTA Pages
You use the Org Authorization Server to perform SSO with Okta for your OpenID Connect apps or to get an access token for the Okta APIs. You can't customize this authorization server with regards to audience, claims, policies, or scopes. Additionally, the resulting access token's issuer is https://${yourOktaOrg}, which indicates that only Okta can consume or validate it. The access token can't be used or validated by your own applications.

Org Authorization Server discovery endpoints
OpenID: https://${yourOktaOrg}/.well-known/openid-configuration
OAuth: https://${yourOktaOrg}/.well-known/oauth-authorization-server

## Type 2 - Custom authorization server
create and apply authorization policies to secure your APIs. An access token that is minted by a custom authorization server is consumed by your APIs.
you can define your own custom OAuth 2.0 [scopes](https://developer.okta.com/docs/guides/customize-authz-server/main/#create-scopes), [claims](https://developer.okta.com/docs/guides/customize-authz-server/main/#create-claims), and [access policies](https://developer.okta.com/docs/guides/customize-authz-server/main/#create-access-policies) to support authorization for your APIs.

pre-configured custom authorization server called default.You can't delete the default custom authorization server. but you can disable it

Use default as the authorization server ID:
https://${yourOktaDomian}/api/v1/authorizationServers/default

For custom authorization servers that you create yourself, the ${authorizationServerId} is a random ID such as aus9o8wzkhckw9TLa0h7z.
https://${yourOktaDomain}/api/v1/authorizationServers/${authorizationServerId}

**Custom authorization server discovery endpoints**
The OpenID and OAuth discovery endpoints for a custom authorization server are:

OpenID: https://${yourOktaDomain}/oauth2/${authorizationServerId}/.well-known/openid-configuration
OAuth: https://${yourOktaDomain}/oauth2/${authorizationServerId}/.well-known/oauth-authorization-server

The OpenID and OAuth discovery endpoints for the default custom authorization server are:

OpenID: https://${yourOktaDomain}/oauth2/default/.well-known/openid-configuration
OAuth: https://${yourOktaDomain}/oauth2/default/.well-known/oauth-authorization-server


https://developer.okta.com/docs/concepts/auth-servers/

**What is an authorization server?**
defines your security boundary, for example “staging” or “production.”
define your own OAuth scopes, claims, and access policies.
apps and your APIs to anchor to a central authorization point

Each authorization server has a unique [issuer URI](https://tools.ietf.org/html/rfc7519#section-4.1.1) and its own signing key for tokens in order to keep proper boundary between security domains.

Authorization server also acts as an [OpenID Connect Provider](http://openid.net/connect/), which means you can request [ID tokens](http://openid.net/specs/openid-connect-core-1_0.html#IDToken) in addition to [access tokens](https://tools.ietf.org/html/rfc6749#section-1.4) from the authorization server endpoints.

[How do I set up an authorization server?](https://help.okta.com/oie/en-us/Content/Topics/Security/API_Access.htm?cshid=API_Access#)
To manage authorization between clients and Okta,

Identify the scopes and claims in your client app and register it with Okta.
Create one or more authorization servers and define the scopes and claims to match those expected by your app.

1. Create the Authorization Server
Name, Audience , URI for the OAuth resource that consumes the Access Tokens
Issuer 
If you enabled and defined a [custom URL domain](https://help.okta.com/oie/en-us/Content/Topics/Settings/settings-configure-custom-URL.htm), the Issuer field defaults to the custom URL and appears in the format Custom URL (https://id.example.com).
Dynamic, which allows either the organizational or custom domain to be used, depending on the request domain.

1. Create Scopes
[Scopes](http://developer.okta.com/docs/api/resources/oauth2.html) represent high-level operations that can be performed on your API endpoints. These are coded into applications, which then ask for them from the authorization server, and the access policy decides which ones to grant and which ones to deny

User Consent to require user consent for this scope.

Select Default scope if you want to allow Okta to grant authorization requests to apps that do not specify scopes on an authorization request. If the client omits the scope parameter in an authorization request, Okta returns all default scopes in the Access Token that are permitted by the access policy rule.


1. Create Claims
statements about the subject or another subject, for example name, role, or email address.
Include in token type if you need ID Token claims
Name, Include in token type ,Value type:claim by a group filter or by an Expression,Include in: Specify whether the claim is valid for any scope, or select the scopes for which it is valid.

1. Create Access Policies
for a  authorization server assign the policy

1. Create Rules for Each Access Policy Assign to All clients, or select The following clients: and enter the name of the clients covered by this access policy.
Rules control the mapping of client, user, and custom scope. For example, you can specify a rule for an access policy so that if the user is assigned to a client, then custom scope Scope1 is valid.

IF Grant type is – Select whether the client is acting on behalf of itself or on behalf of a user. You can select both. If the client is acting on behalf of a user, select any or all of the methods.
AND User is – This option only appears if you checked Client acting on behalf of a user above. You can choose Any user assigned to the app, or define the users further.
AND Scopes requested – Choose the scopes (any scopes, or a list that you specify) that are granted if the user meets any of the conditions.

## Definitions
JSON Web Token (JWT)
      A string representing a set of claims as a JSON object that is
      encoded in a JWS or JWE, enabling the claims to be digitally
      signed or MACed and/or encrypted.

   JWT Claims Set
      A JSON object that contains the claims conveyed by the JWT. The JWT Claims Set represents a JSON object whose members are the claims conveyed by the JWT. There are three classes of JWT Claim Names: Registered Claim Names,
   Public Claim Names, and Private Claim Names.
 
Registered Claim Names : 
1. "iss" (Issuer) Claim "  The "iss" (issuer) claim identifies the principal that issued the JWT. 
2. The "sub" (subject) claim identifies the principal that is the subject of the JWT.  The claims in a JWT are normally statements about the subject.
3. The "aud" (audience) claim identifies the recipients that the JWT is intended for.  Each principal intended to process the JWT MUST identify itself with a value in the audience claim.

   Claim
      A piece of information asserted about a subject.  A claim is
      represented as a name/value pair consisting of a Claim Name and a
      Claim Value.
Tokens contain [claims](http://developer.okta.com/docs/api/resources/oauth2.html?_ga=2.109467525.1274383715.1664388332-2117351579.1664388332) that are statements about the subject or another subject, for example name, role, or email address.

   Claim Name
      The name portion of a claim representation.  A Claim Name is
      always a string.

   Claim Value
      The value portion of a claim representation.  A Claim Value can be
      any JSON value.

   Nested JWT
      A JWT in which nested signing and/or encryption are employed.  In
      Nested JWTs, a JWT is used as the payload or plaintext value of an
      enclosing JWS or JWE structure, respectively.

https://www.rfc-editor.org/rfc/rfc7519#section-4.1.1
https://openid.net/connect/
