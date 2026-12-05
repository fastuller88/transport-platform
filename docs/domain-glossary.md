# Domain glossary

| Term | Meaning in this ecosystem |
| --- | --- |
| Company | A transport operator with its own configuration, staff, routes and departures |
| Place / office | A geographic or operational point used for origin, destination, stops or company activity; source models contain more than one historical representation |
| Route | A configured itinerary with stops and commercial segments |
| Segment / track | The portion of a route requested by a passenger; its relationship to other segments affects seat availability |
| Fare | Pricing associated with a route segment and passenger or sales configuration |
| Vehicle / unit | A physical transport unit and its seat layout |
| Template | Reusable departure configuration applied during planning |
| Timetable | A planning container used to organize scheduled departures |
| Tour / departure | A concrete dated journey with route, departure time, vehicle and driver context |
| Seat hold | A temporary reservation for a seat and segment while a sale is prepared; historical code uses `checking` |
| Ticket | A passenger's travel record for a seat, segment and departure |
| Booking | A grouping of passenger reservations; its document representation differs between Tururuta's historical models and BuscarFly's commercial record |
| Affiliate | A transport company represented in BuscarFly's commercial configuration |
| Tour service | An inventory provider that BuscarFly can query, with Tururuta as the first configured provider in the reviewed flow |
| Departure room | A Socket.IO room keyed by `idTour`, coordinating clients viewing the same departure |
| Payment | In Tururuta, a recorded payment; in BuscarFly's `Payments` model, a configured payment method/provider. The shared name does not mean the same document responsibility |
| Payout | A commercial record intended to track settlement with an affiliate |

## Configuration versus operation

```mermaid
flowchart LR
    Route["Route and fares"] --> Template["Departure template"]
    Template --> Planning["Timetable planning"]
    Planning --> Tour["Dated departure"]
    Vehicle["Vehicle and driver"] --> Tour
    Tour --> Seat["Seat + route segment"]
    Seat --> Ticket["Reservation and ticket"]
```

This is a conceptual relationship map, not a database schema. Detailed document diagrams belong with the backend repositories.
