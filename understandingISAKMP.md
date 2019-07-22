# Internet Security Association and Key Management Protocol (ISAKMP)

## General Overview
* ISAKMP is the protocol for establishing Security Associations (SA) and cryptographic keys in an internet environment. 
* ISAKMP is a part of IKE. 
    * IKE establishes the shared security policy and authenticated keys. 
    * ISAKMP uses IKE for key exchange. 
* Defines payloads for exchanging key generation and authentication data.
* Allows an entity's initial communications to indicate which certificate authorities (CAs) it supports. 
* Overall, 4 goals
    1. authenticating a communicating peer
    2. creation and management of security associations
    3. key generation techniques
    4. threat mitigation 

## Goal 1. Authenticating a communicating peer
* Important to authenticate the entity at the other end of communication. 
* Two categories of authentication mechanisms
    * 1. strong
        * Digital signatures
            * Digital Signature Standard (DDS)
            * Rivest-Shamir-Adleman (RSA) signature
            * How public key digital signatures work
                * each entity requires a public key and a private key
                * certificates bind an entity's identity to its public keys and other security-related information
                * requires third-party for authentication to create, sign and properly distribute certificates
                * for more info, see [Schneier]  
    * 2. weak
        * clear text keys
            * threat of reading with a network sniffer
        * one way hashed, poorly chosen keys with low entropy
        * passwords are not considered because of statements from Internet Architecture Board (IAB)
* For strong authentication, need a Certificate Authority
    * Require an infrastructure for generation, verification, revocation, management and distribution.
    * Current work includes
        * DNSSEC = domain name system security extensions -> will provide signed entity keys in the DNS
        * PKIX = Public Key Infrastructure
    * If no infrastructure exists, the PGP Web of Trust certificates can be used

## Goal 2: Creation and management of security associations
### In creating/establishing
* one side assumes the role of initiator and the other the role of responder
* An SA establishment message consists of a single SA payload followed by at least one, maybe many, Proposal payloads and at least one, maybe many, Transform payloads associated with each Proposal payload
    * Proposal payload provides the initiating entity with the capability to present the responder with protocols and security mechanisms for the SA being negotiated.
        * Identifies protocol for which services and mechanisms are being negotiated. 
        * Contains a Security Parameter Index (SPI).
    * Transform payload provides the initiator the capability to present the responder multiple mechanisms for a given protocol.
        * Allows imitator to present several possible supported transforms for proposed protocol.
        * Contains specific security mechanisms to be used for the designated protocol
### In managing, 
* While bootstrapping, ISAKMP cannot assure security services so it must provide self protection. 
* Thus, ISAKMP SAs managed in their own namespace
* Uses two cookie fields in the ISAKMP header to identify ISAKMP SAs. 
    * The message ID in the Header and SPI field in the Proposal payload are used during SA establishment to identify the SA
* During the SA establishment, a SPI MUST be generated

## Goal 3. Key Generation Techniques
* Key Transport
    * EX: RSA algorithm to encrypt a randomly generated session key with the recipient's public key. The recipient decrypts the random key using his private key. 
        * Both sides have same session key that was created based on input from only one side of the communications
    * Benefit of key transport: less computational overhead 
* Key Generation 
    * EX: Diffie-Hellman (D_H) algorithm
        * Each user mathematically combines the other's public information along with their secret information to compute a shared secret value. 
        * This secret value can be used as the session key.
        * Method generates session key based on public and secret information held by both users. 
    * Benefit is that key used for encryption is based on information held by both users
* Authentication of Key Exchange
    * During protocol: when each party provides proof it has the secret session key before the end of protocol
    * After: authentication must occur in subsequent communications.
* Key exchange symmetry
    * symmetry provided if either party can initiate the exchange and exchanged messages can cross in transit without affected generated keys. 
* Perfect Forward Secrecy
    * If disclosure of longterm secret keying material does not compromise the secrecy of the exchanged keys from previous communications. 

## Goal 4: Threat Mitigation
* Anti-Clogging
    * Cookie or anti-clogging token (ACT) can protect the computing resources without spending excessive CPU to determine identity.
    * Aggressive memory management techniques SHOULD be employed by protocols using ISAKMP that do not go through an initial, anti-clogging only phase.
* Connection Hijacking
    * ISAKMP prevents connection hijacking by lining the authentication key exchange and security association exchanges
        * Prevents complete authentication and then attacker sums in an impersonates one entity during the key and security association exchanges. 
* Man-in-the-Middle Attacks
ISAKMP prevents...
    * insertion of messages -> linking ISAKMP exchanges
    * deleted messages -> the ISAKMP protocol state machine being defined so deleted messages will not cause a partial SA to be created, the state machine will clear all state and return to idle. 
    * reflection of messages -> new cookie with time variant material for each new SA establishment prevents attacks that involve replaying old messages. 
    * redirected messages ->ISAKMP strong authentication requirement prevent an SA from being established with anyone other than the intended party. 
 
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

#### More detailed steps (5)
1. The communicating parties must establish an initiator and responder (2 nodes)
2. The initiator sends the responder a proposal containing a list of protection suites in decreasing order
3. Responder then selects one of the protection suites from proposal and indicates its selection back to imitator
4. Generation of shared key once nodes agree on protection suite
* The SA is composed of protection suite, shared keys, and identities of two parties

#### Proposal communication (5)
* ISAKMP proposal is encoded and carried in Proposal payload and one or more Transform payloads.
    * Proposal payload specifics the security protocol which can be ISAKMP, IPsec ESP, IPsec AH
    * Transform payload lists the exact algorithm of the security protocol

#### Base exchange (5)
* 4 total messages
* KE = key exchange payload defined by ISAKMP framework
* IDi = Identity information of the initiator, IDr = Identity information of the responder
* Nonce = large random number 
* KE = key exchange payload
* HDR is the message header
1. the initiator sends SA proposal 
2. responder replies with its choice of protection suite
3. & 4. keying information and authentication information exchanged
4. shared key established when initiator processes message. Then, the identity information is encrypted.

![](http://what-when-how.com/wp-content/uploads/2012/03/tmp36325.png)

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
* A syntax of the specification of proposed security services.
* A scheme for naming security-relevant information, including encryption algorithms, key change algorithms, security policy attributes, and certificate authorities
* The specific format of the various payload contents. 
* Additional exchange types, if required. 

## Certificate Authority (4)

A certificate authority is an entity that issues digital certificates. A digital certificate certifies the subject's ownership of a public key. Then, others can rely upon signatures or assertions made about the private key that correspond to the public key. Basically, a certificate authority is a trusted third party where the owner is one member and the other is the party relying on the certificate. 

An example of implementing a certificate authority would be when browsing a website using HTTPS instead of HTTP. The goal is to provide communication between a client and a server that can protect against eavesdropping and tampering. 

Again, as with a website, digital certificates are referred to as SSL certificates. The CA is the authority responsible for issuing SSL certificates publicly trusted by web browsers.  

In the alice and bob example, the first thing to do is for alice to ask bob for his public key and bob has to transport the public key back to alice. charles intercepts alices message and can send his own public key to alice. Alice can then send the message thinking bob will get it but instead charles does. An interception! Charles can forward messages to bob. CA is a root of trust so bob goes to CA and tells the CA to valadate his public key. The CA attests that a key belongs to bob. 

## Definitions
* Certificates
    * bind a specific entity's identity to its public keys and other security information (ie privileges, clearances, compartments).
    * used to provide user authentication and privacy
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

## Helpful References 
* [Slide show presentation](https://www.slideshare.net/RajasekarVr/internet-security-association-and-key-management-protocol-isakmp)
    * Two parties, Initiator and Responder, call ISAKMP to establish a SA
    * There are two stages. 
    1. Two peers negotiation a common ISAKMP SA
        * negotiation for: encryption algorithms, hashing algorithms, authentication methods, and DH groups for key agreement
        * pseudo random bit generator is negotiated 
    2. ISAKMP SA is used to exchange key material for IPSec SA
        * Phase II establishes SAs on behalf of other security protocols to protect data traffic 

![Workflow](https://image.slidesharecdn.com/internetsecurityassociationandkeymanagementprotocolisakmp-170518141846/95/internet-security-association-and-key-management-protocol-isakmp-7-1024.jpg?cb=1495117146)
       
* first exchange
    * initiator cookie
    * responder cookie
    * security suite : ESP_DES and ESP HMAC-MD5
* second exchange
    * SKEYID, SKEYID <sub>d</sub>, DKEYID <sub>a</sub>, SKEYID <sub>e</sub>, Nonce, and DH Key
* Third exchange 
    * Hash = PBG(SKEYID, g <sup>xixy</sup> | CKY <sub>i</sub> | CKY <sub>r</sub> | SA <sub>i</sub> | ID_i)
* after third, phase 2 begins.     

## References 
1. RFC 2408
2. [Ramalingam, Rajasekar. Internet Security Association and Key Management Protocol. ](https://www.slideshare.net/RajasekarVr/internet-security-association-and-key-management-protocol-isakmp)
3. [RFC Sourcebook](http://www.networksorcery.com/enp/protocol/isakmp.htm)
4. [Challen, Geoffery. What is a Certificate Authority?](https://www.youtube.com/watch?v=8ItJ-VqYo_s)
5. [what-when-how ISAKMP Overview (IPv6 and IP security)](http://what-when-how.com/ipv6-advanced-protocols-implementation/internet-security-association-and-key-management-protocol-isakmp-overview-ipv6-and-ip-security/)