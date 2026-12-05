# BuscarFly Frontend

The public passenger interface for discovering transport companies, searching journeys, selecting seats and retrieving bookings.

[Source repository](https://github.com/fastuller88/buscarfly-frontend) · [System overview](../../README.md)

## Responsibility model

```mermaid
flowchart TB
    Entry["Vue screens and router"] --> A["Company and journey discovery"]
    Entry --> B["Seat selection and passenger details"]
    Entry --> C["Booking submission and ticket lookup"]
    A --> Boundary["BuscarFly and Tururuta APIs"]
    B --> Boundary
    C --> Boundary
```

This groups responsibilities rather than asserting a one-to-one correspondence with source modules.

## Repository README outline

1. Purpose and primary users.
2. Role in the ecosystem and links to related repositories.
3. Main capabilities and workflows.
4. Component architecture and technology stack.
5. Data or API responsibilities.
6. Configuration and isolated demo instructions, once verified.
7. Implementation status and supporting documentation.

## Detailed diagrams to develop

Passenger journey; dual-backend communication; reservation sequence; client state and real-time updates.

## Shared references

- [Domain glossary](../domain-glossary.md)
- [Business workflows](../business-workflows.md)
- [Implementation status](../implementation-status.md)

This is the initial component guide. Detailed contracts and implementation-specific diagrams will be maintained in the source repository as its documentation is developed.
