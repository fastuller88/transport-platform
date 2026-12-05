# Tururuta & BuscarFly

## Transportation Management and Real-Time Booking Ecosystem

Tururuta and BuscarFly connect the daily operation of a transport company with the passenger's online booking experience. Tururuta organizes routes, fares, vehicles and scheduled departures. BuscarFly makes that inventory discoverable and provides a public journey from trip search to seat selection and booking.

The central business concept is **a seat on a segment of a scheduled departure**. Availability depends on where the passenger boards and leaves the vehicle. Socket.IO coordinates seat-selection updates between clients viewing the same departure.

This repository is the documentation hub for the four application repositories. Start with the system map below, then follow the component guides for each application's responsibilities.

## Two products, one transport workflow

| Product | Users | Responsibilities |
| --- | --- | --- |
| **Tururuta** | Transport company administrators and sales staff | Company configuration, routes and fares, vehicles and drivers, departure planning, seat reservations, tickets and shipments |
| **BuscarFly** | Passengers browsing and booking online | Company discovery, trip search, seat selection, passenger details, booking requests and ticket lookup |

## System overview

The diagram shows product responsibilities and communication channels. It is a logical architecture, not a deployment topology or a guarantee of completed checkout integration.

```mermaid
flowchart TB
    Staff["Transport company staff"] --> TF["Tururuta Frontend\nOperations and planning"]
    Passenger["Passenger"] --> BF["BuscarFly Frontend\nDiscovery and booking"]

    TF -->|"HTTP: operational management"| TB["Tururuta Backend\nTransport inventory and reservations"]
    BF -->|"HTTP: search and seat selection"| TB
    BF -->|"HTTP: services, affiliates and bookings"| BB["BuscarFly Backend\nCommercial booking coordination"]
    BB -->|"Booking confirmation"| TB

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

The booking-confirmation connection expresses the integration responsibility between the backends. See [implementation status](docs/implementation-status.md) for the historical checkout boundary.

## Explore the components

| Component | Source repository | Guide |
| --- | --- | --- |
| Tururuta Frontend | [tururuta-frontend](https://github.com/fastuller88/tururuta-frontend) | [Operations interface](docs/components/tururuta-frontend.md) |
| Tururuta Backend | [tururuta-backend](https://github.com/fastuller88/tururuta-backend) | [Transport domain and API](docs/components/tururuta-backend.md) |
| BuscarFly Frontend | [buscarfly-frontend](https://github.com/fastuller88/buscarfly-frontend) | [Passenger experience](docs/components/buscarfly-frontend.md) |
| BuscarFly Backend | [buscarfly-backend](https://github.com/fastuller88/buscarfly-backend) | [Commercial coordination](docs/components/buscarfly-backend.md) |

Repository access depends on each repository's visibility. Detailed component documentation will be maintained alongside its source as that documentation is developed.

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
- [Implementation status](docs/implementation-status.md): historical scope and integration limitations.
- [Documentation roadmap](docs/documentation-roadmap.md): component README and diagram work planned next.

## Project background

This ecosystem was developed as an individual learning and product-building project, spanning transport operations and an online distribution channel. It remained a development project rather than a production service. The documentation preserves its domain design and explains how the parts fit together.

The source uses Vue 2, Vue Router, Vuex and Axios on the client, Node.js, Express and Mongoose on the server, MongoDB for documents, and Socket.IO for real-time communication.

**Status:** initial documentation draft for review. This repository contains documentation only; it does not provide a runnable deployment or a production-ready payment integration.
