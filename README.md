<p align="center">
  <img src="docs/assets/tururuta-logo.svg" width="300" alt="Tururuta" />
</p>

# Transport Platform

**Tururuta & BuscarFly · Transportation management and real-time booking**

Tururuta and BuscarFly connect the daily operation of a transport company with the passenger's online booking experience. Tururuta organizes routes, fares, vehicles and scheduled departures. BuscarFly makes that inventory discoverable and provides a public journey from trip search to seat selection and booking.

The central business concept is **a seat on a segment of a scheduled departure**. Availability depends on where the passenger boards and leaves the vehicle. Socket.IO coordinates seat-selection updates between clients viewing the same departure.

This repository is the documentation hub for the four application repositories. Start with the system map below, then follow the component guides for each application's responsibilities.

## Start here

1. **Understand the product:** read the [Tururuta user manual](https://github.com/fastuller88/tururuta-frontend/blob/docs/domain-documentation/docs/user-manual.md), with a guide to all 15 original chapters.
2. **See the interface:** explore the [original screen gallery](https://github.com/fastuller88/tururuta-frontend/blob/docs/domain-documentation/docs/screen-gallery.md).
3. **Follow the architecture:** use the system map below, then open the component documentation.

The Tururuta wordmark is reused from its original manual. This hub connects both products without introducing a separate product identity.

## Two products, one transport workflow

| Product | Users | Responsibilities |
| --- | --- | --- |
| **Tururuta** | Transport company administrators and sales staff | Company configuration, routes and fares, vehicles and drivers, departure planning, seat reservations, tickets and shipments |
| **BuscarFly** | Passengers browsing and booking online | Company discovery, trip search, seat selection, passenger details, booking requests and ticket lookup |

## System overview

The diagram shows product responsibilities and communication channels. It presents the logical architecture; implementation details are documented separately.

```mermaid
flowchart TB
    Staff["Transport company staff"] --> TF["Tururuta Frontend\nOperations and planning"]
    Passenger["Passenger"] --> BF["BuscarFly Frontend\nDiscovery and booking"]

    TF -->|"HTTP: operational management"| TB["Tururuta Backend\nTransport inventory and reservations"]
    BF -->|"HTTP: search and seat selection"| TB
    BF -->|"HTTP: services, affiliates and bookings"| BB["BuscarFly Backend\nCommercial booking coordination"]
    BB -->|"Booking coordination"| TB

    subgraph TransportService["Tururuta service"]
        TB
        RT["Socket.IO\nDeparture rooms"]
    end
    TF <-->|"Real-time seat updates"| RT
    BF <-->|"Real-time seat updates"| RT

    TB --> TD[("Operational documents")]
    BB --> BD[("Commercial documents")]
```

A room is identified by the scheduled departure (`idTour`), rather than by the physical bus alone. Clients use the selected route segment to interpret seat changes. The HTTP API persists reservations; Socket.IO distributes updates to the other clients.

The booking-coordination connection expresses the controller’s declared integration responsibility. Follow the [cross-component journey](docs/passenger-journey.md) for the exact division of frontend and backend work.

## Explore the components

| Component | Source repository | Guide |
| --- | --- | --- |
| Tururuta Frontend | [tururuta-frontend](https://github.com/fastuller88/tururuta-frontend) | [Operations interface](docs/components/tururuta-frontend.md) |
| Tururuta Backend | [tururuta-backend](https://github.com/fastuller88/tururuta-backend) | [Transport domain and API](docs/components/tururuta-backend.md) |
| BuscarFly Frontend | [buscarfly-frontend](https://github.com/fastuller88/buscarfly-frontend) | [Passenger experience](docs/components/buscarfly-frontend.md) |
| BuscarFly Backend | [buscarfly-backend](https://github.com/fastuller88/buscarfly-backend) | [Commercial coordination](docs/components/buscarfly-backend.md) |

Repository access depends on each repository's visibility. The Tururuta documentation is available for review in the [frontend README](https://github.com/fastuller88/tururuta-frontend/blob/docs/domain-documentation/README.md) and [backend README](https://github.com/fastuller88/tururuta-backend/blob/docs/domain-documentation/README.md). These links point to documentation branches while the draft pull requests are reviewed.

## Key workflows

1. **Configure the operation:** define company locations, routes, fares, vehicles and drivers.
2. **Plan departures:** use templates and timetables to generate dated departures with operational context.
3. **Discover journeys:** search across transport companies or within a company's offer.
4. **Select seats:** request a temporary reservation for a route segment and distribute selection changes in real time.
5. **Coordinate the booking:** collect passenger and payment details, coordinate confirmation with the transport service and prepare booking records and tickets.

Read the [workflow diagrams](docs/business-workflows.md) for planning, reservation and commercial coordination.

## Documentation map

- [Architecture](docs/architecture.md): boundaries, communication and data ownership.
- [Business workflows](docs/business-workflows.md): sequence diagrams for the main journeys.
- [Domain glossary](docs/domain-glossary.md): routes, segments, templates, timetables, departures and bookings.
- [Product evolution](docs/product-evolution.md): how the operational platform connects to the public booking channel.
- [Documentation baseline](docs/implementation-status.md): reviewed revisions and interpretation conventions.
- [Documentation roadmap](docs/documentation-roadmap.md): completed component guides and remaining review work.
- [Cross-component passenger journey](docs/passenger-journey.md): all four applications and their responsibilities.

## Technology stack

The source uses Vue 2, Vue Router, Vuex and Axios on the client, Node.js, Express and Mongoose on the server, MongoDB for documents, and Socket.IO for real-time communication.

**Documentation status:** component documentation is available on review branches for all four repositories. This hub connects the operator and passenger journeys; application code remains unchanged.

## Repository documentation

| Component | README on documentation branch |
| --- | --- |
| tururuta-frontend | [Read the component guide](https://github.com/fastuller88/tururuta-frontend/blob/docs/domain-documentation/README.md) |
| tururuta-backend | [Read the component guide](https://github.com/fastuller88/tururuta-backend/blob/docs/domain-documentation/README.md) |
| buscarfly-frontend | [Read the component guide](https://github.com/fastuller88/buscarfly-frontend/blob/docs/domain-documentation/README.md) |
| buscarfly-backend | [Read the component guide](https://github.com/fastuller88/buscarfly-backend/blob/docs/domain-documentation/README.md) |
