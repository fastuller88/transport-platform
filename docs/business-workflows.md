# Business workflows

## Plan dated departures

```mermaid
sequenceDiagram
    actor Operator
    participant UI as Tururuta Frontend
    participant API as Tururuta Backend
    participant DB as Operational documents
    Operator->>UI: Choose timetable, template and date range
    UI->>UI: Prepare dated departure proposals
    UI->>API: Submit departures
    API->>DB: Read company routes and fare configuration
    DB-->>API: Configuration
    API->>API: Compose segment times and departure context
    API->>DB: Create Tours
    API-->>UI: Planning result
    UI-->>Operator: Display planned departures
```

Templates reduce repeated planning work. A timetable groups the operation; a Tour is a concrete departure. The frontend prepares the schedule and the backend expands it with operational configuration.

## Coordinate seat selection

```mermaid
sequenceDiagram
    actor Passenger
    participant A as Selecting client
    participant API as Tururuta Backend
    participant DB as Tours
    participant RT as Socket.IO
    participant B as Other clients in departure room
    A->>RT: Join ROOM using idTour
    B->>RT: Join ROOM using idTour
    Passenger->>A: Select a seat for a segment
    A->>API: Request temporary seat reservation
    API->>DB: Read availability and request reservation write
    API-->>A: Reservation response
    A->>RT: SEND_MESSAGE with seat change
    RT-->>B: MESSAGE for the departure room
    B->>B: Interpret segment overlap and update seat display
    Passenger->>A: Release selected seat
    A->>API: Release reservation
    API-->>A: Release response
    A->>RT: SEND_MESSAGE requesting refresh
    RT-->>B: Refresh notification
    B->>API: Reload seat availability
    API-->>B: Current seat representation
```

This sequence represents the client-driven notification flow. The selecting client sends the HTTP request, then broadcasts a seat change after receiving the response. Other clients interpret the message for their selected route segment.

## Coordinate a commercial booking

The following sequence expresses the commercial coordination declared by the controller and its helper functions. It is a responsibility model, not an execution trace. See the [BuscarFly booking contract](https://github.com/fastuller88/buscarfly-backend/blob/docs/domain-documentation/docs/booking-workflow.md) for the request and record definitions.

```mermaid
sequenceDiagram
    actor Passenger
    participant UI as BuscarFly Frontend
    participant BCF as BuscarFly Backend
    participant Transport as Tururuta Backend
    participant Records as Commercial documents
    Passenger->>UI: Complete passenger and payment details
    UI->>BCF: Submit booking request
    Note over BCF: Payment processing boundary
    BCF->>Transport: Confirm transport booking
    Transport-->>BCF: Passenger ticket information
    BCF->>Records: Record Booking, Sales and Payouts
    BCF-->>Passenger: Send confirmation email
    BCF-->>UI: Booking result
    Passenger->>UI: Retrieve booking
    UI->>BCF: Request booking by reference
    BCF->>Records: Find booking
    Records-->>BCF: Booking and tickets
    BCF-->>UI: Ticket information
```

## Reservation lifecycle

The next diagram is a business model for review, not a literal enumeration of all stored status values.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Held: Select seat and segment
    Held --> Available: Release or expiry
    Held --> Confirmed: Confirm sale
    Confirmed --> Cancelled: Cancel ticket
    Cancelled --> Available: Restore inventory when applicable
```

Rebooking combines releasing the old allocation and confirming a new one. Read the component workflows for the source-specific handling of segments, cancellation and expiry.
