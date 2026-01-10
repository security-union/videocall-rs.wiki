# Meeting Ownership Requirements

## Join a Meeting

- host and attendees must be authenticated ids with the identity provider
- host
  - creates a meeting and receives url for meeting from api:  https://meet.google.com/efj-wphx-ujm
  - optionally can add attendee ids to the meeting as optional or required
  - must navigate to url for the meeting to be started
  - must allow attendees who navigate to the meeting url into the call
    - a message is shown when an attendee is in the waitroom
    - host must admit waiting attendees into the call in order for attendees to participate
- attendees
  - can navigate to meeting url
  - must be allowed into the call by the host to participate
  - shown a wait room screen until host allows them to participate

```mermaid
flowchart TD
    subgraph Authentication
        A[User] --> B{Authenticated with<br>Identity Provider?}
        B -->|No| C[Authentication Required]
        C --> B
        B -->|Yes| D{User Role}
    end

    subgraph Host Flow
        D -->|Host| E[Create Meeting via API]
        E --> F[Receive Meeting URL]
        F --> G[Optionally Add Attendees<br>as Required/Optional]
        G --> H[Navigate to Meeting URL]
        H --> I[Meeting Started]
        I --> J{Attendee in<br>Wait Room?}
        J -->|Yes| K[Show Notification]
        K --> L{Admit Attendee?}
        L -->|Yes| M[Attendee Joins Call]
        L -->|No| J
        J -->|No| I
    end

    subgraph Attendee Flow
        D -->|Attendee| N[Navigate to Meeting URL]
        N --> O[Enter Wait Room]
        O --> P[Wait Room Screen Shown]
        P --> Q{Admitted by Host?}
        Q -->|No| P
        Q -->|Yes| R[Join Call & Participate]
    end

    M -.-> R
```
