## Certificate

## Certificate Authority

# Stores
Trust or Key store are the repositories
contain cryptographic artifacts like certificates and private keys

## Trust Store
contains the signer certificates (also known as certificate authority certificates) which the endpoint trusts.
javax.net.ssl.trustStore is used to specify Truststore.

## Key Store
 contains personal certificates, plus the corresponding private keys that are used to identify the owner of the certificate
javax.net.ssl.keyStore is used to specify Keystore

## Transport Layer Security (TLS)
TLS protocol supersedes the Secure Sockets Layer (SSL) protocol and the terms are often used interchangeably
An encrypted TLS connection is established after a handshake takes place between the client and the server
2 layers TLS Record Protocol and the TLS Handshake Protocol

TLS Record Protocol provides connection security where The connection is private. Secret key cryptography is used for data encryption
TLS Handshake Protocol provides connection security where peer’s identity can be authenticated by using public key cryptography. negotiation of a shared secret is secure

## SASL

## SCRAM