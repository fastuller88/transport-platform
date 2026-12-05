# One transport workflow across four applications

[System overview](../README.md) · [Business workflows](business-workflows.md)

## From planning to seat selection

```mermaid
sequenceDiagram
    participant Staff as Tururuta Frontend
    participant TR as Tururuta Backend
    participant BF as BuscarFly Frontend
    participant BB as BuscarFly Backend
    participant RT as Tururuta Socket.IO
    Staff->>Staff: Prepare planning dates and departure proposals
    Staff->>TR: Submit operational planning
    TR-->>Staff: Dated departure records
    BF->>BB: Request transport services
    BB-->>BF: Service configuration
    BF->>TR: Request places and company context
    TR-->>BF: Search context
    BF->>BF: Build origin, destination and date query
    BF->>TR: Search schedules
    TR-->>BF: Journey and fare information
    BF->>BF: Apply terminal, time and vehicle filters
    BF->>TR: Load departure and segment seats
    TR-->>BF: Seat and booking-track data
    BF->>RT: ROOM(idTour)
    Staff->>RT: ROOM(idTour) when viewing that departure
    BF->>BF: Check displayed selection and seat-count limit
    BF->>TR: Request temporary seat reservation
    TR-->>BF: Reservation response
    BF->>RT: SEND_MESSAGE with seat change
    RT-->>Staff: MESSAGE for departure viewers
    Staff->>Staff: Interpret affected segment and update display
    BF->>BB: Request affiliate methods and fee settings
    BB-->>BF: Commercial configuration
    BF->>BF: Validate passenger forms and calculate summary
    BF->>BB: Submit assembled booking request
    Note over BF,BB: Booking coordination is described in the backend guide
```

This sequence follows the source-defined success branches for planning and seat-selection responses. It shows the frontend's calculations and direct calls rather than routing all actions through BuscarFly Backend.

## Responsibility at each boundary

| Information or action | Responsible components |
| --- | --- |
| Reusable operational configuration | Tururuta's operator interface and backend |
| Concrete dated departure | Prepared through Tururuta Frontend and composed/persisted by Tururuta Backend |
| Passenger-facing search and filters | BuscarFly Frontend with direct Tururuta API calls |
| Temporary seat hold or release | BuscarFly Frontend requests; Tururuta Backend handles storage operations |
| Shared seat-selection display | Client interpretation plus Tururuta Socket.IO departure rooms |
| Passenger rows and displayed price | BuscarFly Frontend, using fares and commercial settings |
| Affiliate and payment-method definitions | BuscarFly Backend |
| Commercial booking request | Assembled by BuscarFly Frontend; received by BuscarFly Backend |
| Stored booking lookup | BuscarFly Frontend and BuscarFly Backend |

## Detailed reading

- [Operator manual](https://github.com/fastuller88/tururuta-frontend/blob/docs/domain-documentation/docs/user-manual.md)
- [Tururuta API](https://github.com/fastuller88/tururuta-backend/blob/docs/domain-documentation/docs/api-reference.md)
- [Passenger screen guide](https://github.com/fastuller88/buscarfly-frontend/blob/docs/domain-documentation/docs/passenger-journey.md)
- [BuscarFly booking contract](https://github.com/fastuller88/buscarfly-backend/blob/docs/domain-documentation/docs/booking-workflow.md)

Diagrams describe product responsibilities and source control flow. They do not establish that every branch has been exercised in a running environment.
