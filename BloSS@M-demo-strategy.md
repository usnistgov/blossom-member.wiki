Summary of discussed points for blossom demo.
1. User opens blossom pages, click on join button, agree to MOU, click on enroll user button and redirected to [blossom-oscal](https://github.com/usnistgov/blossom-oscal) GitHub repository.

* For demo, assume AWS-AMB peer node is already setup upon clicking the join button, because provisioning a node takes too much time for demo purposes.
2. Use a session ID to link all the operations for one demo set
* GitHub Action to create a session ID (YEARMONTHDAY-TIMESECONDS), a session ID corresponds to all users associated with one demo session
* branch name in handshake file is the session ID `s-TIMESTAMP`
* For each session ID a separate branch is used to store all information
* `.sims/session.lock` contains only one line of text - the session ID
* When creating a new session, replace the session ID with a new one
* When submitting create/delete user request in GitHub, automatically use the most recent session ID
* Since session ID in `session.lock` is replaced when creating a new session, multiple sessions are not maintained simultaneously
* The session ID is generated in a separate action from creating a user. As a result, the session ID persists.

3. EC2 clone of the repo will be maintained for the entire demo and use the session ID to push back the information to GitHub in the appropriate branch identified using the session ID
Approach will ensure that a new demo can be freshly started, and all previous attempts are stored if needed

4. The EC2 Clone will be considered GPRC platform will be used for the assessment the dashboard is running on the infrastructure. There is no need constantly clone the repo generate additional traffic that will cost if something goes wrong or new can be started. 

5. The log file generated in the clone can be pushed back to GitHub in the branch defined by the session ID.

6. All demos are using the blossom-nist identity which belongs to operational environment

7. In the sub directory oscal artifact we will maintain zero-day SSP and final SSP Have all fields populated. The zero day SSP is equivalent to a template which can be also pushed to the generic repository.

