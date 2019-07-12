# Internet Security Association and Key Management Protocol (ISAKMP)

## General Overview
* ISAKMP is the protocol that specifies the mechanics of the key exchange.
    * Protocol for establishing Security Associations (SA) and cryptographic keys in an internet environment. 
* ISAKMP is a part of IKE. 
    * IKE establishes the shared security policy and authenticated keys. 
    * ISAKMP uses IKE for key exchange. 
* Defines payloads for exchanging key generation and authentication data.
* Allows an entity's initial communications to indicate which certificate authorities (CAs) it supports. 
* Overall, 4 goals
    * 1. authenticating a communicating peer
    * 2. creation and management of security associations
    * 3. key generation techniques
    * 4. threat mitigation

## Security Associations (SA)
* In general, the relationship between two or more entities that describes how the entities will utilize security series to communicate securely. 
* Contain all information required for execution of various network security services
    * IP layer services (header authentication, payload encapsulation)
    * transport or application layer services 
    * self-protection of negotiation traffic
* Must support host-oriented certificates for lower layer protocols and user-oriented certificates for higher level protocols.
* Must support different encryption algorithms, authentication mechanisms, and key establishment algorithms for other security protocols, as well as IP Security. 

## Requirements 
* SA establishment MUST be part of the key management protocol defined for IP based networks. 

## Steps
* As stated, the general definition states that ISAKMP provides the protocol exchanges to establish a security association between negotiation entities followed by the establishment of a security association by these negotiating entities on behalf of some protocol. 
1. An initial protocol exchange allows a basic set of security attributes to be agreed upon
    * indicates the authentication method
    * indicates key exchange
    * If a basic set of security attributes is already in place, initial ISAKMP exchange may be skipped. The establishment of a security association can be done directly. 
2. Established Security Association (SA) can be used for subsequent communications. 

## Authentication
* Important to authenticate the entity at the other end of communication. 
* Two categories of authentication mechanisms
    * 1. strong
        * Digital Signature Standard (DDS)
        * Rivest-Shamir-Adleman (RSA) signature
    * 2. weak
        * clear text keys
        * one way hashed, poorly chosen keys

## Naming 
* Entity's name is its identity.
* Bound to public keys
* Certificate Authority (CA) defines naming semantics
* Certificate verified => name verified => name has meaning within CA 
* EX: Web of Trust 
    * Names bound with public keys. 
    * Name is an email address which has meaning to only those that who understand email. 

## Domain of Interpretation (DOI)
Defines the following
* A situation (the set of information that will be used to determine the required security service)
* The set of security policies that must, and may, be supported.
* A syntax fo the specification of proposed security services.
* A scheme for naming security-relevant information, including encryption algorithms, key change algorithms, security policy attributes, and certificate authorities
* The specific format of the various payload contents. 
* Additional exchange types, if required. 

## Definitions
* Certificates
    * bind a specific entity's identity to its public keys and other security information (ie privileges, clearances, compartments).
* Domain of Interpretation
    * defines payload formats, exchange types, and conventions for name security-relevant information such as security policies or cryptographic algorithms and modes. 
* Name
    * an entity's identity, bound to public keys. 
* Payload
    * part of the transmitted data that contains the actual message.
* Security Associations
    * establishment of shared security attributes between two network entities to support secure communication
    * a simplex (one-way channel) and logical connection that endorses and provides a secure data connection between network devices
* Situation
    * contains all fo the security-relevant information that a system considers necessary to decide the security services required to protect the session being negotiated.