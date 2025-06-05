# BloSS@M ATO Process (Discussion Minutes)

## What we want

* The ability for an external auditor to verify that the document presented to the chaincode matches what is sent to them

## What we know we cannot have

* Sending some full documents (SSP, AR, POAMs, Control Catalogs, etc.) in general is infeasible
  * Hyperledger Fabric has a hard message size limit (<4MB)
  * Larger documents could cause consensus issues (HLF is designed for small transactions)
  * This could potentially be addressed in the far future if OSCAL/Metaschema supported [ProtoBuff](https://protobuf.dev/), though the size reduction would likely still make larger documents infeasible
* Secure Enclave computing cannot be used with AMB

## What we view as potential ways forward

* Solution 1: Only store digests of documents on chain
  * Could we store a hash, structured digest (merkle tree?), and signature of individual documents on chain?
  * Pro/Con:
    * ++ Small message size
    * ++ Simple chaincode implementation
    * -- More complexity pushed to the client
    * -- Less trust (cannot perform validation of input documents on chain)

* Solution 2: Use encrypted S3 bucket for documents
    * Could we store the OSCAL artifacts in an encrypted S3 bucket that the AO (when logged in) can decrypt and access the artifacts (more like the end-device HD) to review, accept risk, issue the ATO token when done. Maybe a key escrow can be used for GI auditors or other authorized officials that need to see the content of the bucket?
    * Pro/Con: 
        * TBD
---

## ATO Steps
*Based on the group conversation.*

(**BOLD** are steps/items to capture on the chain)

1. The first step is for the organization to sign the **MOU - "Contract to Join"**, which contains:
   1. Preselected security controls that must be addressed.
   2. An outline of the assessment method, and expectations for what is produced.
2. The organization deploys a member node, on their own infrastructure, that will participate in the information exchange.
3. The controls for the member node are documented in an System Security Plan (SSP).
4. An assessment plan is developed to assess the controls for the implemented system.
5. An assessment is performed, and results are recorded in an assessment result.
6. Any findings from the assessment are documented in a Plan of Action and Milestone (POAM) document.
7. The organizational (local) Authorizing Official (AO) conducts a review of risk.
8. The POAMs are addressed at AO discretion, based on risk tolerance.
9. **The AO produces a document along with unresolved POAMs (Attestation/ATO memo)** that serves as Authority to Operate.
10. **Any unresolved POAMs are reported to the federation.** 
11. This process of fix or assume risk may be repeated as necessary to address outstanding POAMs in order to meet promised milestones.
12. The ATO document and POAMs will be reviewed by all federation members.
13. This will include a critical controls evaluation/review.
14. **Feedback by all parties in the federation will be shared, and any conditions for joining the federation will be discussed** 
15. **The federation will vote in or out on the new organizational member.**
16. Access to POAMS/ATO docs by organization.
17. **The last step allows the new organizational member to communicate commitment to join the federation.**
18. At this point, the new member is able to participate in the information exchange (in this case, license acquisition).
19. **Monitor for changes on an ongoing basis** 
20. **Record system changes.**
21. Reassess. Go to #5 (or #4 if the plan requires adjustment.)
22. Reauthorize the members.

### Information Exchange Actors

![Actors Diagram](https://gist.githubusercontent.com/Compton-NIST/5a0d1e87d28b0415f08a27748ee7c27b/raw/66d0dfa71c1f8e804b990f56e630f695c0a31339/Diagram%20-%20Actors.drawio.svg)

---

## Remaining Questions for next meeting.

- Who has access?
- What documents?
- Where do those documents live? (on-chain vs off-chain vs combo)

---

## ATO MEMO TEMPLATE (NOT OSCAL-like)

```
<Memo Date>


MEMORANDUM TO:	<System Owner First Name Initial Last Name>, 
                <System Name>

FROM:	    <Authorizing Official First Name Initial Last Name>,              Authorizing Official for <Organization Name>
            <Chief Privacy Officer First Name Initial Last Name>,              Chief Privacy Officer for <Organization Name>

SUBJECT:	AUTHORIZATION TO OPERATE <SYSTEM NAME>.


This memorandum authorizes operation of <System Name> starting <Date>. In support of authorization, the <System Name> security authorization package was developed, a security control assessment was conducted, and a Security Assessment Report (SAR) was produced.

<System Name> is categorized at the <System Security Categorization Level> (confidentiality of <low, moderate, high>, integrity of <low, moderate, high>, availability of <low, moderate, high>) sensitivity level. Any increase in the sensitivity level for <System Name> will be approved by the Authorizing Official and the Chief Privacy Officer for the system.  

After reviewing provided system security documentation, I have determined that the risk to the organizations operations, assets, or individuals resulting from the operation of the information system is acceptable. 

I am issuing an Authorization to Operate (ATO) for <System Name> in its existing operating environment. <System Name> is authorized to operate without any restrictions. This ATO will remain in effect if the System Owner conducts continuous monitoring, the results of the continuous monitoring do not identify an increase in risk levels, and the conditions below are met.

Authorization to Operate Conditions:

•	The System Security Plan must be updated as changes occur due to vulnerability scan or continuous monitoring results.
•	Annual <System Name> Contingency Plan testing is conducted.
•	All weaknesses identified by the vulnerability scans and continuous monitoring are  documented in Plan of Action and Milestones (POAMs).
•	The Authorizing Official and the Chief Privacy Officer are notified if there are any changes to <System Name> security posture.
•	The Authorizing Official and the Chief Privacy Officer for <System Name> will approve any changes to the <System Name> categorization levels.


_________________________________________________________________
<Authorizing Official First Name Initial Last Name>, 
Authorizing Official <Organization Name>

    
_________________________________________________________________
<Chief Privacy Officer First Name Initial Last Name> 
Chief Privacy Officer for <Organization Name>
```

## ATO Chaincode Workflows
* Any reference to All AOs refers to AOs of AUTHORIZED organizations only.
* SP = Service Provider
* RO = Requesting Organization

### Bootstrapping
```mermaid
sequenceDiagram
  actor SP AO
  participant Blossom Chaincode

  SP AO-)Blossom Chaincode: bootstrap:Bootstrap
  SP AO-)Blossom Chaincode: mou:UpdateMOU
```

### Joining
```mermaid
sequenceDiagram
  actor RO AO
  participant Blossom Chaincode

  RO AO-)Blossom Chaincode: mou:GetMOU
  RO AO-)Blossom Chaincode: mou:SignMOU

  Note over RO AO, Blossom Chiancode: Vote Process

  RO AO-)Blossom Chaincode: mou:Join

```

### ATO Process
```mermaid
sequenceDiagram
  actor RO AO
  participant Blossom Chaincode
  actor All AOs
  
  RO AO-)Blossom Chaincode: ato:CreateATO
  All AOs-)Blossom Chaincode: ato:SubmitFeedback
  RO AO-)Blossom Chaincode: ato:UpdateATO

```

### Voting Process
```mermaid
sequenceDiagram
  actor RO AO
  participant Blossom Chaincode
  actor All AOs
  actor SP AO
  actor Vote Initiator or SP AO

  All AOs-)Blossom Chaincode: vote:InitiateVote
  RO AO-)Blossom Chaincode: vote:InitiateVote
  All AOs-)Blossom Chaincode: vote:GetOngoingVote
  All AOs-)Blossom Chaincode: vote:Vote
  Vote Initiator or SP AO-)Blossom Chaincode: vote:CertifyOngoingVote
```