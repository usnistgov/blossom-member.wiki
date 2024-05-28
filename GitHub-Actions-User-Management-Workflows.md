

## The User Creation Workflow

```mermaid

sequenceDiagram

  User -> System Owner: Account Request [GH:Action by User]
  System Owner->>System Owner: Approves Account Creation [GH:Action Persited]
  System Owner-->>+System Administrator: Create New User Account [GH:Action]
  System Administrator-->>+User: Account Created [eMail: User Notification]!
  System Administrator-->>-System Owner: Account Created [GH:Action]!


```