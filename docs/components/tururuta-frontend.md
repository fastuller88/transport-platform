# Tururuta Frontend

The operator interface for company configuration, departure planning, seat reservations, tickets and shipments.

[Source repository](https://github.com/fastuller88/tururuta-frontend) · [System overview](../../README.md)

## Responsibility model

```mermaid
flowchart TB
    Entry["Vue screens and router"] --> A["Company and route setup"]
    Entry --> B["Templates and timetable planning"]
    Entry --> C["Seat selection and ticket workflows"]
    A --> Boundary["Tururuta HTTP API"]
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

Operator journeys; module relationships; timetable planning sequence; real-time seat coordination.

## Shared references

- [Domain glossary](../domain-glossary.md)
- [Business workflows](../business-workflows.md)
- [Implementation status](../implementation-status.md)

This is the initial component guide. Detailed contracts and implementation-specific diagrams will be maintained in the source repository as its documentation is developed.
