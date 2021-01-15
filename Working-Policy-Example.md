# Goal 

In the Policy repo, we defined the dependent types that are used to accomplish our goal ensuring the target does not share confidential information. Here, we outline a working example. 

# Request 

The first thing that happens is the appraiser sends a request, **R**. The syntax for a request is a Copland phrase or term. 

There are two languages for terms. The first way we wrote the terms was to index them based on the evidence they produced. This means that each term will capture the evidence that it would produce. This way is used for the subset typed way of defining privacy policy.  

```
  Inductive term : evidence -> Type :=
  | TMeas : forall e, term e
  | THash : forall e, term e -> term EHash
  | TCrypt : forall e p, term e -> term (ECrypt e p)
  | TSig : forall e p, term e -> term (ESig e p)
  | TSeq : forall e f, term e -> term f -> term (ESeq e f)
  | TPar : forall e f, term e -> term f -> term (EPar e f)
  | TAt : forall e p, term e -> term (EAt p e).
``` 

The second way we defined terms included the privacy policy in the type definition. This means in order to generate a term, the privacy policy must be satisfied. This is a static check that ensure no sensitive information is shared. 

```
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
```


# Proposal 

The proposal includes a list of all possible terms that the target generates that may satisfy the appraiser request. It is sent from the target to the appraiser. The proposal may include the exact term that the appraiser requested. If the requested term violates the target's privacy policy then that term would not be in the proposal.  

# Virus Checking Example 

The first and simplest example is the virus checking example. In this case, the appraiser requests virus checking results from the target and uses those results to make a security decision. 

The request looks like 

`R` = @<sub>p</sub> [(ASP _vc a p t_)]

The possible evidence that may be returned is `mt`, for absence of evidence, `U hs (H vc)`, for a hash of the virus checker, or `SS (U hs (H vc)) (U hs (H sf))` a hash of the virus checker and a hash of the signature file. All together, these phrases can be seen below. This is the list of possible evidences that the target generates as a result of the request. 

`P`<sub>1</sub> = {mt, U hs (H vc), SS (U hs (H vc)) (U hs (H sf))}

Lets then say the privacy policy filters of the third piece of evidence because it includes a Hash of the signature file and that is considered sensitive information. The proposal then looks like 

`P`<sub>2</sub> = {mt, U hs (H vc)}

A more complicated example is when the target asks the appraiser for the following request. 

`R` =  @<sub>p</sub> {n} [@<sub>q</sub> {n} [(ASP m c ̄ q ss) → SIG] → @<sub>ma</sub> {n} [(ASP h b ̄ p v) → SIG] → (ASP vc a ̄ p t) → SIG]

Once the target receives this phrase, they generate all the possible terms that fit this request. 

t<sub>1</sub> =  @<sub>p</sub> {n} [@<sub>q</sub> {n} [(ASP m c ̄ q ss) → SIG] → @<sub>ma</sub> {n} [(ASP h b ̄ p v) → SIG] → (ASP vc a ̄ p t) → SIG]

t<sub>2</sub> = @<sub>p</sub> {n} [ @<sub>ma</sub> {n} [(ASP h b ̄ p v) → SIG] → (ASP vc a ̄ p t) → SIG]

t<sub>3</sub> = @<sub>p</sub> {n} [(ASP vc a ̄ p t) → SIG]

t<sub>4</sub> = @t<sub>p</sub> [(ASP vc a ̄ p t)]

Let's now say that sending a measurement of the signature server is sharing sensitive information for the target. The target filters out t<sub>1</sub> with the privacy policy. This means that the signature server blob would be marked as red. The proposal that the target replies with looks like 

`P` = {t<sub>2</sub>,t<sub>3</sub>,t<sub>4</sub>}

After receiving the proposal, the appraiser orders the terms and chooses one for attestation. This is beyond the scope of this work as we only touch on the privacy policy. 