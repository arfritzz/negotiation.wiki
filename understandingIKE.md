# The Internet Key Exchange (IKE)
#### All information found on this page can be referenced from RFC 2409 published November 1998 written by Harkins & Carrel.

***

#### Background: 
* ISAKMP = framework for authentication and key exchange without defining the key exchange.
    * Key independent = supports different key exchanges

***

### Goal of IKE: 
* combine Oakley (Orm96) and SKEME (SKEME) with ISAKMP to obtain authenticated keying material for ISAKMP and other security associations
    * Orm96 = series of key exchanges (modes) with detailed services of each 
        * perfect forward secrecy for keys, identity protection, and authentication
    * SKEME = versatile key exchange technique with anonymity, repudiability, and quick key refreshment
* IKE creates the cryptographic keys used to 
    * authenticate IPsec peers, 
    * negotiates and distributes IPsec encryption keys,
    * automatically establishes IPsec security associations.

#### Outcomes with IKE
* Purpose = to negotiate and provide authenticated keying material for, security associations in a protected manner
* Implement IKE can be used for negotiating virtual private networks (VPNs) and also for **providing a remote user from a remote site access to a secure host or network**
* Can also use Client Mode. 
    * Where the negotiating parties are not the endpoints for which security association negotiation is taking place.
    * identities of the end parties remain hidden.

## Negotiated attributes
* encryption algortim
* hash algorithm
* authentication method
* information about a group over which to do Diffie-Hellman

*** 

### Exchanges

#### Two Methods

Main Mode

* Instantiation of ISAKMP Identity Protect Exchange
    * First two messages negotiate policy
    * Next two exchange Diffie-Hellman public values and ancillary data (nonces)
    * Last two authenticate the Diffie-Hellman Exchange
* Influences the composition of payloads, not purpose 

Aggressive Mode
* instantiation of the ISAKMP Aggressive Exchange. 
    * First two messages negotiate policy exchange Diffie-Hellman public values and ancillary data necessary for the exchange
    * Second message authenticates the responder
    * Third message authenticates the initiator and provides a proof of participation in the exchange
    * Final message MAY NOT be sent under protection of ISAKMP SA allowing each party to postpone exponentiation until negotiation exchange is complete. If final payload is cleared, no final message is needed. 

#### Two Phases

##### Phase one (authenticating peers)
ISAKMP peers establish a secure, authenticated channel with which to negotiate the security associations (SAs)
    * "Main Mode" and "Aggressive Mode" 

##### Phase two (establishing SA)
Security Associations are negotiated for encrypting and authenticating the ensuing exchanges of user data.
 * "Quick Mode" MUST ONLY be used in phase 2 and accomplishes a phase 2 exchange
 * "New Group Mode" is not really phase one or phase two but serves to establish a new group to be used in future negotiations. 

##### IKE Proposal (1)
* an IKE proposal is a set of algorithms that two peers use to secure the IKE negotiation between them. 
* The IKE negotiation begins with each peer agreeing on a common (shared) IKE policy (policy contains shared security parameters)
    * can create multiple, prioritized policies at each peer to ensure that at least one policy matches a remove peer's policy.
    * can select multiple algorithms and modulus groups from which peers can choose (you might want different proposals to give higher priority).
    * can define several IKE proposals per VPN.

***

#### Notation / Definitions

CKY-I & CKI-R
  * Initiator's and Responder's cookie, respectively, from ISAKMP header.

g^xi and g^xr
  * The Diffie-Hellman (DH) public values of the initiator and responder respectively

g^xy
  * The Diffie-Hellman shared secret. 

HDR
  * An ISAKMP header whose exchange type is the mode
  * HDR* indicates payload encryption

IDx
  * identification payload for "x".
    * xii or xir for initiator or responder during phase one
    * xui or xur for user initiator and responder during phase two

KE
  * Key exchange payload which contains the public information exchanged in a Diffie-Hellman exchange
  * No particular encoding used for date of a KE payload

Nx
  * The nonce payload.
  * x can be 
    * i or r for ISAKMP initiator and responder respectively

 < P > _ b 
  * Indicates the body of payload <P>-- the ISAKMP generic vpayload is not included

Perfect Forward Secrecy (PFS)
  * Single key will permit access to only data protected by a single key.
  * Key MUST NOT be used to derive any additional keys.
  * Material derived MUST NOT be used to derive any more keys.

Security Association (SA)
  * An SA negotiation paylaod with one or more proposals
  * **Initiator MAY provide multiple proposals for negotiation; responded MUST reply with only one**
  * SA is a set of policy and keys used to protect information. 

SAi_b
  * Entire body of the SA payload (minus the ISAKMP generic header)-- i.e. the DOI, situation, all proposals and all transforms offered by the Initiator

[x]
  * Indicates that x is optional

***

#### Works Cited
1. [Users Guide](https://www.cisco.com/c/en/us/td/docs/security/security_management/cisco_security_manager/security_manager/4-1/user/guide/CSMUserGuide_wrapper/vpipsec.html)

