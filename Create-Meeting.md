# Meeting Ownership Requirements

## Create a Meeting

- host and attendees must be authenticated ids with the identity provider
- meetings are identified by a unique id
  - meetings are create by calling the create meeting api
    - optional api parameters
      - meeting id
        - if id is not provided, the system generates one
      - attendee list (up to 100 ids)
      - meeting password
    - the meeting meta is stored at create request time (not at start time)
    - the meta schema:
    - ```json
        { 
          "host": "<id>",
          "createdTimestamp": 0, // epoch time (utc), system acquired
          "state": "<state>", // idle, active
          "attendees": [], // optional
          "password": "<hashed pw>" // optional
        }
    ```
  - create meeting api responds with
    - meeting id, if successful
    - error, if unsuccesful

note: once a meeting is created, and assigned an id, it remains in the system db table.  will design the purge process after this is implemented



```mermaid
flowchart TD
    A[Host calls Create Meeting API] --> B{Is host authenticated?}
    B -->|No| C[Return Authentication Error]
    B -->|Yes| D{Meeting ID provided?}
    
    D -->|No| E[System generates unique Meeting ID]
    D -->|Yes| F{Meeting ID already exists?}

    F -->|Yes| X[Return Error: Meeting already exists]
    F -->|No| Y[Use provided Meeting ID]

    E --> G[Process optional parameters]
    Y --> G
    
    G --> H{Attendee list provided?}
    H -->|Yes| I{Attendees ≤ 100?}
    I -->|No| J[Return Error: Too many attendees]
    I -->|Yes| L[Continue with attendees]
    H -->|No| L[Continue without attendees]

    L --> O{Password provided?}
    O -->|Yes| P[Hash password]
    O -->|No| Q[Continue without password]
    
    P --> R[Store Meeting Metadata]
    Q --> R
    
    R --> S[(Database)]
    
    S --> T{Storage successful?}
    T -->|Yes| U[Return Meeting ID]
    T -->|No| V[Return Error]
    
    subgraph Metadata Schema
        W["host: id
        createdTimestamp: epoch UTC
        state: idle
        attendees: []
        password: hashed pw"]
    end
    
    R -.-> W
```
