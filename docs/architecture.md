# Architecture

The ecosystem has two product boundaries. **Tururuta owns transport operations and inventory. BuscarFly provides the public discovery and commercial booking channel.** Each product has a browser application and an HTTP backend.

## Communication responsibilities

| Caller | Destination | Purpose |
| --- | --- | --- |
| Tururuta Frontend | Tururuta Backend | Configure companies, plan departures and manage operational sales |
| BuscarFly Frontend | Tururuta Backend | Retrieve places and journeys, load seats, request and release temporary reservations |
| BuscarFly Frontend | BuscarFly Backend | Discover service configuration, retrieve affiliate options, submit bookings and retrieve tickets |
| BuscarFly Backend | Tururuta Backend | Coordinate transport booking confirmation; retrieve places for sitemap generation |
| Both frontends | Tururuta Socket.IO service | Join a departure room and exchange seat-change notifications |

These are application boundaries. Separate databases in the overview represent logical ownership; they do not assert separate database servers. The four repositories should not automatically be described as independently deployable microservices.

## Transport operation

```mermaid
flowchart LR
    UI["Tururuta Frontend"] --> Routes["HTTP routes and access middleware"]
    Routes --> Config["Company and route configuration"]
    Routes --> Plan["Departure planning"]
    Routes --> Seats["Reservations and tickets"]
    Routes --> Shipment["Shipments"]
    Config --> Company[("Companies_ / Company_Places")]
    Plan --> Tours[("Tours")]
    Seats --> Tours
    Seats --> Payments[("Payments / Clients / Counters")]
    Shipment --> Tours
    Shipment --> Payments
```

Company documents contain reusable configuration. Tours represent concrete dated departures and carry copies of route, vehicle, driver and company information. Seats contain segment reservations. Payments and clients support sales and subsequent lookup.

## Public booking channel

```mermaid
flowchart LR
    UI["BuscarFly Frontend"] --> Config["Services and affiliate configuration"]
    UI --> Booking["Booking coordination"]
    UI --> Lookup["Ticket lookup"]
    Config --> Services[("TourServices / Affiliates / Payment methods")]
    Booking --> Transport["Tururuta reservation API"]
    Booking --> Records[("Booking / Sales / Payouts")]
    Booking --> Mail["Confirmation email"]
    Lookup --> Records
```

This is a responsibility diagram. The historical checkout implementation is incomplete; the commercial sequence is described separately from validated runtime behavior in [implementation status](implementation-status.md).

## Public access and integration access

A passenger can browse a public catalog without a personal account. This is distinct from how one application authenticates to another API. Historical clients use configured service credentials for some public-facing journeys. A maintained implementation should expose only the catalog fields needed by the passenger and keep private integration credentials on the server.

## Real-time coordination

Socket.IO runs with the Tururuta service. Clients join rooms using `idTour`. Seat notifications update views for the relevant route segment; a refresh notification causes a new HTTP availability read.

Real-time visibility and reservation consistency are separate responsibilities. The transport API must make the authoritative availability decision; notification delivery alone cannot guarantee exclusivity under concurrent requests.

## Diagram conventions

- Flowcharts describe logical responsibilities and communication.
- Sequence diagrams describe the order of business interactions.
- MongoDB models distinguish embedded documents, explicit references and logical identifiers.
- Proposed behavior and historical implementation limits are identified in prose, rather than embedded in connection labels.
