# Website architecture

[Back to project](../README.md) | [Live website](https://flycompliant.com/)

## Conceptual architecture
The diagram illustrates typical relationships between the detected components. It is not a verified production topology.

```mermaid
flowchart TD
    A[Website visitor] --> B[Public corporate website]
    B --> C[WordPress CMS]
    C --> D[Astra theme and Elementor]
    C --> E[PHP application layer]
    E --> F[(MySQL database)]
    C --> G[Form and presentation plugins]
    B --> H[Browser JavaScript libraries]
    C -.-> I[LiteSpeed Cache]
```

## Component boundaries
- WordPress provides the content management foundation; Astra and Elementor are detected presentation technologies.
- PHP and MySQL are detected application and data technologies.
- Contact Form 7 and Metform are detected; their routing and storage configurations are unknown.
- LiteSpeed and Apache were both reported by the detection tool; actual server topology is unverified.
- LevelFlight is a separate client product and is not represented as work delivered by Anjali.

See [technology overview](../docs/technology-overview.md).
