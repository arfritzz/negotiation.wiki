# Goal

The goal of this page is to understand the different ways to implement the Privacy Policy. Currently, we have used dependent types and indexed types. I am writing this to understand what we know and where we need to go. 

# Remote Attestation 

The goal of Remote Attestation is to allow an appriser to make trust decisions about a target. This is accomplished using Copland phrases where the appraiser is able to request that the target measure a component(s) of its system. The target then executes the measurement and generates a result. This result is called evidence. 

# Negotiation 

Currently, Remote Attestation supports an appraiser asking a target to perform some measurement where the target then executes that measurement and generates evidence to be returned to the appraiser. The problem is this structure is too rigid for the variety of trust scenarios that exist. Thus, we introduce Negotiation. In Negotiation, an appraiser can send the target an attestation **request**. The request composed of the term that the apprisers wishes the target would execute. However, due to situational circumstances and identities, the target may or may not be able to generate that evidence. In either case, the target generates a list of all possible terms that satisfy the request and sends them back to the appriser as the **proposal**. The appriser looks at the proposal and selects a term that it believes is the best for attestation. It sends that term back to the target where attestation is completed to determine if the two systems should trust each other. 

Negotiation exists in alignment with the Principles of Remote Attestation. There are five principles but we are specifically concerned with the principles of **constrained disclosure** and **comprehensive information**. We aim to ensure that the target 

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

When the concept of Remote Attestation was born, five guiding principles were established. The one that impacts policy is the desire for **constrained disclosure**.That is, the target should be able to decide what information is shareable and what must be kept private. We represent this with our notion of privacy policy. 

There is a privacy policy for both the target and the appriser. For the appriser, the privacy policy protects the terms that can be sent in the request. There should be no terms in the request that compromise the appriser. For the target, there should be no terms sent in the proposal that compromise the target. Basically, both the target and the appriser should not share information that expose or jeopardize their system. 

# Selection Policy 

There is a selection policy for the target and appraiser. Once the target receives the request, it must determine which terms satisfy it. It uses the selection policy to determine acceptable terms and then the privacy policy to filter those terms. For the appraiser, the selection policy is useful after they have received the proposal. The appraiser implements the selection policy to choose the best term for attestation. 

# Indexed Policy 

In negotiation, we must check to ensure that a term satisfies the privacy policy where it is not vulnerable to exposing the target system's 

```
  Inductive evidence : place -> Type :=
  | EBlob : forall p, class -> evidence p
  | EHash : forall p, evidence p
  | EPrivKey : forall p, evidence p
  | EPubKey : forall p, evidence p
  | ESessKey : forall p, nat -> evidence p
  | ECrypt : forall p q, evidence q -> place -> evidence p
  | ESig : forall p q, evidence q -> place -> evidence p
  | ESeq : forall p q r, evidence p -> evidence q -> evidence r
  | EPar : forall p q r, evidence p -> evidence q -> evidence r
  | EAt : forall q, place -> evidence q -> evidence q.

  Inductive term p : (evidence p) -> Type :=
  | TMeas : forall e, term e
  | THash : forall e, term e -> privPolicy (EHash p) -> term (EHash p)
  | TCrypt :
      forall e q, term e -> privPolicy (ECrypt p e q) -> term (ECrypt p e q)
  | TSig :
      forall e q, term e -> privPolicy (ESig p e q) -> term (ESig p e q)
  | TSeq : forall e f,
      term e -> privPolicy e -> term f -> privPolicy f -> term (ESeq p e f)
  | TPar : forall e f,
      term e -> privPolicy e -> term f -> privPolicy f -> term (EPar p e f)
  | TAt : forall p' e, 
      term e -> privPolicy e -> term (EAt p' e).

  Fixpoint privPolicy p (e:evidence p): Prop :=
    match e with
    | EHash _ => True
    | EBlob _ red => True
    | EBlob _ green => True
    | EPrivKey _ => False
    | EPubKey _ => True
    | ESessKey _ _ => False
    | ESig _ e' _ => privPolicy e'
    | ECrypt _ _ _ => True
    | ESeq _ l r => (privPolicy l) /\ (privPolicy r)
    | EPar _ l r => (privPolicy l) /\ (privPolicy r)
    | EAt _ e' => privPolicy e'
    end.
```

# Dependent Policy

  ``` 
  Inductive evidence : Type :=
  | EBlob : class -> evidence
  | EHash : evidence
  | EPrivKey : place -> evidence
  | EPubKey : place -> evidence
  | ESessKey : nat -> evidence
  | ECrypt : evidence -> place -> evidence
  | ESig : evidence -> place -> evidence
  | ESeq : evidence -> evidence -> evidence
  | EPar : evidence -> evidence -> evidence
  | EAt : place -> evidence -> evidence.

  Inductive term : evidence -> Type :=
  | TMeas : forall e, term e
  | THash : forall e, term e -> term EHash
  | TCrypt : forall e p, term e -> term (ECrypt e p)
  | TSig : forall e p, term e -> term (ESig e p)
  | TSeq : forall e f, term e -> term f -> term (ESeq e f)
  | TPar : forall e f, term e -> term f -> term (EPar e f)
  | TAt : forall e p, term e -> term (EAt p e).

  Fixpoint privPolicy (e:evidence): bool :=
    match e with
    | EHash => true
    | EBlob red => false
    | EBlob green => true
    | EPrivKey _ => false
    | EPubKey _ => true
    | ESessKey _ => false
    | ESig e' _ => privPolicy e'
    | ECrypt _ _ => true
    | ESeq l r => andb (privPolicy l) (privPolicy r)
    | EPar l r => andb (privPolicy l) (privPolicy r)
    | EAt p e' => privPolicy e' 
    end.
```

# TO DOs 
1. document indexed types 
2. think about at. what should it look like and is it needed? 