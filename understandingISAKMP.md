# Internet Security Association and Key Management Protocol (ISAKMP)

## General Overview
* ISAKMP is the protocol that specifies the mechanics of the key exchange.
    * Protocol for establishing Security Associations (SA) and cryptographic keys in an internet environment. 
* ISAKMP is a part of IKE. 
    * IKE establishes the shared security policy and authenticated keys. 
    * ISAKMP uses IKE for key exchange. 
* Defines payloads for exchanging key generation and authentication data.

## Security Associations (SA)
* In general, the relationship between tow or more entities that describes how the entities will utilize security series to communicate securely. 
* Contain all information required for execution of various network security services
    * IP layer services (header authentication, payload encapsulation)
    * transport or application layer services 
    * self-protection of negotiation traffic
* Must support host-oriented certificates for lower layer protocols and user-oriented certificates for higher level protocols.
* Must support different encryption algorithms, authentication mechanisms, and key establishment algorithms for other security protocols, as well as IP Security. 

## Definitions
* payload
    * part of the transmitted data that contains the actual message.
* Security Associations
    * establishment of shared security attributes between two network entities to support secure communication
    * a simplex (one-way channel) and logical connection that endorses and provides a secure data connection between network devices