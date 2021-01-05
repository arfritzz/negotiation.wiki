# Goal

The goal of this page is to understand the different ways to implement the Privacy Policy. Currently, we have used dependent types and indexed types. I am writing this to understand what we know and where we need to go. 

# Remote Attestation 

The goal of Remote Attestation is to allow an appriser to make trust decisions about a target. This is accomplished using Copland phrases where the appraiser is able to request that the target measure a component(s) of its system. The target then executes the measurement and generates a result. This result is called evidence. 

# Negotiation 

Currently, Remote Attestation supports an appraiser asking for a measurement to be performed and then the target executing that measurement and returning the evidence. The problem is this structure is too rigid for the variety of trust scenarios that exist. Thus, we introduce Negotiation. In Negotiation, an appraiser can send the target an attestation **request**. The request composed of the term that the apprisers wishes the target would generate evidence for. However, due to circumstances, the target may or may not be able to generate that evidence. In either case, the target generates a list of all possible terms that satisfy the request while also no sharing private information and send them back to the appriser as the **proposal**. The appriser looks at the proposal and selects a term that is deems acceptable for attestation and sends that term back to the target. The target and appriser then perform attestation to determine if the two systems should trust each other. 

## Terms 

Terms are equivalent to the Mitre notation of a Copland Phrase. Some examples of terms include hashing, signing, and copying. Terms can also be sequenced linearly and in parallel. There is also an "at" term where an appriser can request the measurement be taken at a certain place. 

## Evidence 

Evidence is the result of appraisal. Each term becomes evidence according to the event semantics. For negotiation, the event semantics are out of scope. It is only important to note that terms produce evidence and some evidence may be deemed private and need to be kept secret. For example, the private key should never appear blatantly in the evidence as that could comprise the target. 

## Places 

A place is the location where the measurement is occurring. An appriser uses places to ask the target to measure specific locations. Places are denoted with natural numbers. 

## Class

The class is a data type we implemented for Negotiation. It has two constructors: red and green. The red constructor is used to state that the information is classified and should not be shared. The green constructor means that the term is does not violate any privacy policy and can be shared without compromising the system.  

> Inductive class : Type :=  
> | red : class   
> | green : class.

# Privacy Policy 

There is a privacy policy for both the target and the appriser. For the appriser, the privacy policy protects the terms that can be sent in the request. There should be no terms in the request that compromise the appriser. For the target, there should be no terms sent in the proposal that compromise the target. Basically, both the target and the appriser should not share information that expose or jeopardize their system. 

# Selection Policy 

There is a selection policy for the target and appraiser. Once the target receives the request, it must determine which terms satisfy it. It uses the selection policy to determine acceptable terms and then the privacy policy to filter those terms. For the appraiser, the selection policy is useful after they have received the proposal. The appraiser implements the selection policy to choose the best term for attestation. 

# Indexed Policy 



# Dependent Policy