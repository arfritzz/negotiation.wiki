# The Internet Key Exchange (IKE)
#### All information found on this page can be referenced from RFC 2409 published November 1998 written by Harkins & Carrel.

***

Background: 
* ISAKMP = framework for authentication and key exchange without defining the key exchange.
    * Key independent = supports different key exchanges

***

### Goal of IKE: 
* combine Oakley (Orm96) and SKEME (SKEME) with ISAKMP to obtain authenticated keying material for ISAKMP and other security associations
    * Orm96 = series of key exchanges (modes) with detailed services of each 
        * perfect forward secrecy for keys, identity protection, and authentication
    * SKEME = versatile key exchange technique with anonymity, repudiability, and quick key refreshment

### Outcomes with IKE
* Purpose = to negotiate and provide authenticated keying material for, security associations in a protected manner
* Implement IKE can be used for negotiating virtual private networks (VPNs) and also for **providing a remote user from a remote site access to a secure host or network**
* Can also use Client mode. 
    * Where the negotiating parties are not the endpoints for which security association negotiation is taking place.
    * identities of the end parties remain hidden.