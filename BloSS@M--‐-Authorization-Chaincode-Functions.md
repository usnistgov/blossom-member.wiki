# Authorization Chaincode Functions

## Overview
Blossom Smart Contracts information is available in the [README](<https://raw.githubusercontent.com/usnistgov/blossom-chaincode/main/README.md>) file in the [usnistgov/blossom-chaincode](https://github.com/usnistgov/blossom-chaincode) repo.
NOTE: The `chaincode` directory in this repo is obsolete and no longer used. I t will be archived soon.

## Invocation
Java chaincode requires you to specify the chaincode name, contract name, and function name in order to invoke or query.

The contract names are:
- bootstrap
- account
- ato
- mou
- vote

### Command line
Specify the chaincode name using the -n arg. Prepend the contract name and a semi colon to the function name in the -c arg.

```shell
peer chaincode query ... -n authorization -c '{"function":"account:GetAccounts","Args":[]}'
```

### Node SDK
Specify the chaincode name and contract name in the fabric-network.Network#getContract method. Then pass the function name to fabric-network.Contract#submitTransaction.

```javascript
let contract = network.getContract("authorization", "account")
contract.evaluateTransaction("GetAccounts")

let contract = network.getContract("authorization", "ato");
contract.submitTransaction("CreateATO")
```

## Data Model

### Account
```java 
public class Account {
    private String id;
    private Status status;
    private int mouVersion;
    private boolean joined;
}
```

### AccountHistorySnapshot
```java 
public class AccountHistorySnapshot {
    private String txID;
    private String timestamp;
    private Account account;
}
```

### ATO
```java 
public class ATO {
    private String id;
    private String creationTimestamp;
    private String lastUpdatedTimestamp;
    private int version;
    private String memo;
    private String artifacts;
    private List<Feedback> feedback;
}
```

### Feedback
```java 
public class Feedback {
    private int atoVersion;
    private String targetAccountId;
    private String comments;
}
```

### MOU

```java 
public class MOU {
    private String text;
    private int version;
    private String timestamp;
}
```

### Vote

```java 
public class Vote {
    private String id;
    private String initiatingAccountId;
    private String targetAccountId;
    private Status statusChange;
    private String reason;
    private Threshold threshold;
    private List<String> voters;
    private Map<String, Boolean> submittedVotes;
    private Result result;
}
```

#### Threshold
```java 
public enum Threshold {
    MAJORITY(.5),
    SUPER_MAJORITY(.66);
}
```

#### Result
```java 
public enum Result {
    ONGOING,
    PASSED,
    FAILED,
    ABORTED
}
```

#### Status
```java 
public enum Status implements Serializable {
    AUTHORIZED,
    PENDING,
    UNAUTHORIZED;
}
```

## bootstrap

### Bootstrap
``` java 
/**
 * Bootstrap the Blossom authorization chaincode by initializing the NGAC policy. The account identified by the ADMINMSP
 * constant in the policy.pml file will automatically be set to AUTHORIZED. Once additional members are added to the
 * network, those members may vote (using a super majority) to rescind the Blossom Admin's authorized status if deemed
 * necessary.
 *
 * NGAC: Only an Authorizing Official from the ADMINMSP can call this function.
 *
 * @param ctx Chaincode context which stores the requesting CID and exposes world state functions.
 * @throws ChaincodeException If the Bootstrap method has already been called.
 * @throws ChaincodeException If there is an error building the initial NGAC policy configuration.
 * @throws ChaincodeException If there is an error reading the policy file.
 */
@Transaction()
public void Bootstrap(Context ctx)
```

## mou

### UpdateMOU
``` java
/**
 * Update the Blossom MOU.
 *
 * NGAC: Only an Authorizing Official in the ADMINMSP can call this function.
 *
 * event:
 *  - name: "UpdateMOU"
 *  - payload: a serialized MOU object
 *
 * @param ctx Fabric context object.
 * @param text The contents of the MOU.
 * @throws ChaincodeException If the cid is unauthorized or there is an error checking if the cid is unauthorized.
 */
@Transaction
public void UpdateMOU(Context ctx, String text)
```

### GetMOU
``` java 
/**
 * Get the latest MOU.
 *
 * @param ctx Fabric context object.
 * @return an MOU object.
 * @throws ChaincodeException is the MOU has not been created yet.
 */
@Transaction
public MOU GetMOU(Context ctx)
```

### GetMOUHistory
``` java 
/**
 * Get the history of MOU updates.
 *
 * @param ctx Fabric context object.
 *
 * @return a List of MOU objects representing the history of MOU updates.
 */
@Transaction
public MOU[] GetMOUHistory(Context ctx)
```

### SignMOU
``` java 
/**
 * Sign the provided version of the MOU for the member in the cid. The act of signing the fabric transaction with
 * the provided version represents the signing process. The version must be the most recent.
 *
 * NGAC: Only users with the Authorizing Official role may call this function. This function will also create the
 * account in the policy if it doesn't already exist.
 *
 * event:
 *  - name: "SignMOU"
 *  - payload: a serialized Account object
 *
 * @param ctx Fabric context object.
 * @param version The version of the MOU the cid is signing.
 * @throws ChaincodeException If the cid is unauthorized or there is an error checking if the cid is unauthorized.
 * @throws ChaincodeException If the version being signed is not the same as the latest version.
 * @throws ChaincodeException If the account has already signed the provided MOU version.
 */
@Transaction
public void SignMOU(Context ctx, int version)
```

## account

### Join
```java 
/**
 * Join signals the members intent to join the information exchange. This function does not have any impact on the
 * status of the member as that is completed during the voting process before this.
 *
 * NGAC: the member must have already been voted as AUTHORIZED in order to join.
 *
 * event:
 *  - name: "Join"
 *  - payload: a serialized Account object
 *
 * @param ctx Fabric context object.
 * @throws ChaincodeException If the cid MSPID has not signed the MOU first.
 * @throws ChaincodeException If the cid MSPID has already joined.
 * @throws ChaincodeException If the cid is unauthorized or there is an error checking if the cid is unauthorized.
 */
@Transaction
public void Join(Context ctx)
```

### GetAccounts
```java
/**
 * Get all accounts in Blossom and their statuses.
 * <p>
 * NGAC: none.
 *
 * @param ctx Fabric context object.
 *
 * @return A list of Accounts.
 */
@Transaction
public Account[] GetAccounts(Context ctx)
```

### GetAccount
```java 
/**
 * Get the account with the given name.
 *
 * NGAC: none.
 *
 * @param ctx Fabric context object.
 * @param accountId The account to return.
 * @return The account information of the account with the given MSPID.
 * @throws ChaincodeException if an account with the given MSPID does not exist.
 */
@Transaction
public Account GetAccount(Context ctx, String accountId)
```

### GetAccountStatus
```java 
/**
 * Get the status of the account that the requesting CID belongs to.
 * <p>
 * NGAC: none.
 *
 * @param ctx Fabric context object.
 *
 * @return The status of the account.
 *
 * @throws ChaincodeException If the account in the CID does not exist.
 */
@Transaction
public String GetAccountStatus(Context ctx)
```

### GetAccountHistory
```java 
/**
 * Get the history for a given account identified by the mspid. Each historySnapshot will contain the TxID and
 * timestamp of the update and the account information at the point in time.
 * <p>
 * NGAC: none.
 *
 * @param ctx       Fabric context object.
 * @param accountId The MSPID of the account to get the history for.
 *
 * @return A list of HistorySnapshots containing the history of the given account.
 */
@Transaction
public AccountHistorySnapshot[] GetAccountHistory(Context ctx, String accountId)
```

## ato

### CreateATO
```java 
/**
 * Create a new ATO for the account the CID belongs to. This will create a new ID using the transaction
 * id, reset the version to 1, and remove feedback from the previous version. The memo and artifacts must be
 * embedded in the transient field of the fabric context.
 *
 * Transient Data: {"memo": "memo text", "artifacts": "artifacts text"}
 *
 * event:
 *  - name: "CreateATO"
 *  - payload: a serialized Account object
 *
 * @param ctx Fabric context object.
 * @throws ChaincodeException If the cid is unauthorized or there is an error checking if the cid is unauthorized.
 */
@Transaction
public void CreateATO(Context ctx)
```

#### Transient Data
ATO information is passed using transient data.
```json
{
  "memo": "memo text", 
  "artifacts": "artifacts text"
}
```

### UpdateATO
```java 
/**
 * Update the ATO for the account the CID belongs to. This will increment the ATO version and update
 * the memo and artifacts fields. If either parameter is empty or null, the existing value will not be updated. The
 * memo and artifacts must be embedded in the transient field of the fabric context.
 *
 * Transient Data: {"memo": "memo text", "artifacts": "artifacts text"}
 *
 * event:
 *  - name: "UpdateATO"
 *  - payload: a serialized Account object
 *
 * @param ctx Fabric context object.
 * @throws ChaincodeException If the cid is unauthorized or there is an error checking if the cid is unauthorized.
 * @throws ChaincodeException If the account's ATO has not been created yet.
 */
@Transaction
public void UpdateATO(Context ctx)
```

#### Transient Data
ATO information is passed using transient data.
```json
{
  "memo": "memo text", 
  "artifacts": "artifacts text"
}
```

### GetATO
```java 
/**
 * Get teh ATO for the given member. It is not possible to get the history of the ATO since it is stored in the
 * members implicit private data collection which does not support key history.
 *
 * NGAC: CID must be authorized in order to view the ATO of another member. They do not need to be authorized to
 * see their own ATO.
 *
 * @param ctx Fabric context object.
 * @param accountId The member to get the ATO for.
 * @return The ATO of the given member.
 */
@Transaction
public ATO GetATO(Context ctx, String accountId)
```

### SubmitFeedback
```java 
/**
 * Submit feedback on a member's ATO. The provided ATO version must match the member's current ATO version to ensure
 * the feedback is happening on the most recent version. The comments are stored in a string. The targetAccountId,
 * atoVersion, and comments must be embedded in the transient field of the fabric context.
 *
 * Transient Data: {"targetAccountId": "target id", "atoVersion": "ato version #", "comments": "comments text"}
 *
 * NGAC: All members can submit feedback on their own ATOs (i.e. respond directly to feedback from others). Only
 * authorized members can submit feedback to others.
 *
 * event:
 *  - name: "SubmitFeedback"
 *  - payload: a serialized Account object
 *
 * @param ctx Fabric context object.
 * @throws ChaincodeException If the cid is unauthorized or there is an error checking if the cid is unauthorized.
 * @throws ChaincodeException If the target account has not created an ATO yet.
 * @throws ChaincodeException If the feedback is targeting the wrong ATO version.
 */
@Transaction
public void SubmitFeedback(Context ctx)
```

#### Transient Data
Feedback information is passed using transient data.
```json
{
  "targetAccountId": "target id", 
  "atoVersion": "ato version #", 
  "comments": "comments text"
}
```

## vote

### InitiateVote
```java 
/**
 * Initiate a vote to change the status of a Blossom member. The initiating member and the ADMINMSP will be able
 * to certify the vote. Only one vote can be ongiong at a time. Votes on the ADMINMSP require a super majority
 * (> 2/3) to pass, while all other members require a simple majority (> 1/2) to pass.
 *
 * NGAC: Only users with the "Authorizing Official" attribute can initiate a vote. Successfully casting a vote also
 * depends on the vote configuration.
 *
 * event:
 *  - name: "InitiateVote"
 *  - payload: a serialized Vote object
 *
 * @param ctx Fabric context object.
 * @param targetAccountId The MSPID of the target of the vote.
 * @param statusChange A string representation of the intended status change if the vote is successful.
 * @param reason The reason for initiating the vote. Can be null or empty.
 * @throws ChaincodeException If the cid is unauthorized or there is an error checking if the cid is unauthorized.
 * @throws ChaincodeException If the target member does not exist.
 * @throws ChaincodeException If there is already an ongoing vote.
 */
@Transaction
public void InitiateVote(Context ctx, String targetAccountId, String statusChange, String reason)
```

### Vote
```java 
/**
 * Vote as the requesting CID's MSPID for a vote with the given ID and target member. Members can overwrite their
 * votes as long as the vote has not been certified yet. How members vote will be available in the world state.
 *
 * NGAC: Only users with the "Authorizing Official" attribute can vote. Only authorized members at the time of
 * initiation are abel to vote.
 *
 * event:
 *  - name: "Vote"
 *  - payload: a serialized Vote object
 *
 * @param ctx Fabric context object.
 * @param value The requesting CID's vote. True is "yes" and false is "no".
 * @throws ChaincodeException If there is no ongoing vote.
 * @throws ChaincodeException If the requesting CID cannot vote.
 */
@Transaction
public void Vote(Context ctx, boolean value)
```

### CertifyOngoingVote
```java 
/**
 * Certify a vote by checking if the cast ballots lead to a pass or fail. An exception will be thrown if there are not
 * enough votes to pass or fail.
 *
 * NGAC: Only the vote initiator or ADMINMSP can certify a vote. The ADMINMSP must be AUTHORIZED to certify.
 *
 * @param ctx Fabric context object.
 * @return true if the vote passed, false if it failed.
 * @throws ChaincodeException if there is no ongoing vote.
 * @throws ChaincodeException if there are not enough votes to certify.
 */
@Transaction
public boolean CertifyOngoingVote(Context ctx)
```

### GetOngoingVote
```java 
/**
 * Get the ongoing vote.
 *
 * NGAC: none.
 *
 * @param ctx Fabric context object.
 * @return The vote with the given ID and target member.
 * @throws ChaincodeException If there is no ongoing vote.
 */
@Transaction
public Vote GetOngoingVote(Context ctx)
```

### GetVoteHistory
```java 
/**
 * Get the history of votes in which the provided member was the target of.
 *
 * @param ctx    Fabric context object.
 * @param member The target member.
 *
 * @return a list of Vote objects.
 */
@Transaction
public Vote[] GetVoteHistory(Context ctx, String member)
```


