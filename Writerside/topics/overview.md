# Open Library Connect Overview

**Open Library Connect (OLC)** is an open, vendor-independent infrastructure initiative designed to connect analogue library components, digital signage, reading rooms, and library management systems into a unified, secure ecosystem.

---

## Mission & Goals

The project aims to provide an open architecture built on free and open-source software (FOSS), eliminating proprietary lock-in and avoiding high licensing costs for libraries:

- **Hardware & Peripherals**: Interconnect RFID gates/readers, barcode scanners, circulation desks, and self-service kiosks.
- **Display Systems**: Deliver real-time information and content to controllable public screens and digital reading rooms.
- **Catalog & Digital Integration**: Link seamlessly with library management systems (ILS/LMS), OPACs, and digital archives.
- **Simplicity & Accessibility**: Ensure small community libraries with limited network capabilities can participate without costly infrastructure changes (e.g. no VPNs or public static IPs needed).

---

## Core Components

```mermaid
graph TD
    subgraph "Trust Authority"
        MV["minivault (mTLS CA)"]
    end
    subgraph "Messaging Backbone"
        WSB["wsbroker (WebSocket Broker)"]
    end
    subgraph "Connected Endpoints"
        HW["Hardware & Peripherals (RFID, Barcode, Desks)"]
        DS["Displays & Digital Reading Rooms"]
        CAT["Library Catalogs & ILS/LMS"]
    end

    MV -.->|"Issues Certificates"| HW
    MV -.->|"Issues Certificates"| DS
    MV -.->|"Issues Certificates"| CAT
    MV -.->|"Issues Certificates"| WSB

    HW ===|"mTLS WebSockets"| WSB
    DS ===|"mTLS WebSockets"| WSB
    CAT ===|"mTLS WebSockets"| WSB
```

### Key Repositories

- **[wsbroker](https://gitlab.switch.ch/ub-unibas/library-infrastructure/wsbroker)**: Central WebSocket messaging hub facilitating full-duplex communication over standard web ports.
- **[wsbrokerclient](https://gitlab.switch.ch/ub-unibas/library-infrastructure/wsbrokerclient)**: Go client library for connecting edge devices, applications, and services to `wsbroker`.
- **[minivault](https://gitlab.switch.ch/ub-unibas/cloudservices/minivault)**: Micro-PKI and certificate authority service issuing X.509 certificates to enforce mutual TLS (mTLS) and fine-grained channel permissions.
- **[minivaultclient](https://gitlab.switch.ch/ub-unibas/cloudservices/minivaultclient)**: Go client library handling automated certificate retrieval and renewal with `minivault`.
- **[client-java](https://github.com/Open-LibraryConnect/client-java)**: Java client libraries (`minivaultclient`, `certloader`, `wsbrokerclient`) providing dynamic mTLS certificate rotation and real-time WebSocket communication for JVM applications.
- **[rfid-java](https://github.com/Open-LibraryConnect/rfid-java)**: RFID hardware integration suite and headless daemon (`rfid-headless`) for FEIG RFID readers, ISO 28560-2 tag handling, and real-time event dispatching over OLC WebSockets.

---

## Security Model

All communication across Open Library Connect is secured using **Mutual TLS (mTLS)**:
1. Every client (station, reader, screen, backend service) obtains an X.509 certificate via `minivault`.
2. When connecting to `wsbroker`, both parties verify each other's cryptographic identity.
3. Access to specific WebSocket channels and topics is restricted based on client identity and permissions embedded within the certificate.
