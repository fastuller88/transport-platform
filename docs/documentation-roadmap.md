# Documentation roadmap

## Initial hub

- Product narrative and four-component system overview.
- Architecture responsibilities and communication channels.
- Planning, seat coordination and commercial booking sequences.
- Shared domain vocabulary and implementation-status notes.
- Component guide outlines linked to the source repositories.

## Component documentation

Each source repository should receive its own README and supporting documents. The guides in this hub define that scope; they do not replace repository-local contracts.

| Repository | Next documentation deliverables |
| --- | --- |
| Tururuta Frontend | Operator journeys, planning components, reservation UI responsibilities and screenshots |
| Tururuta Backend | API catalog, MongoDB document model, reservation rules and event contracts |
| BuscarFly Frontend | Passenger journeys, calls to both backends, state management and screenshots |
| BuscarFly Backend | Provider integration, commercial document model, booking contract and checkout state handling |

## Publication preparation

Prepare example configuration, remove embedded credentials from the release material, resolve credential rotation and history treatment, and use synthetic demo data. The owner identifies the historical backups as test data; this hub does not copy those backups.

## Review conventions

Keep the public-facing documentation in English. Maintain product-level diagrams here and detailed component diagrams next to their code. Distinguish observed behavior, conceptual models and proposed changes. Update the implementation-status page when functionality is verified or repaired.
