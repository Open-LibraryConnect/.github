# Open Library Connect (OLC)

**Open Library Connect (OLC)** is an open, vendor-independent infrastructure initiative designed to modernize and interconnect library environments of all sizes. By providing a resilient, free, and open-source software (FOSS) ecosystem, OLC bridges physical hardware devices, digital media, display systems, and institutional catalogs into a cohesive, secure, and extensible network.

The core objective is to maximize public utility, accessibility, and operational efficiency while eliminating costly proprietary vendor lock-in and high-maintenance legacy infrastructure.

---

## Table of Contents

- [Vision & Key Objectives](#vision--key-objectives)
- [System Architecture](#system-architecture)
  - [Ecosystem Overview Diagram](#ecosystem-overview-diagram)
  - [Core Architectural Layers](#core-architectural-layers)
- [Core Components & Repositories](#core-components--repositories)
  - [Communication Backbone (`wsbroker` & `wsbrokerclient`)](#communication-backbone-wsbroker--wsbrokerclient)
  - [Security & Identity Infrastructure (`minivault` & `minivaultclient`)](#security--identity-infrastructure-minivault--minivaultclient)
  - [Java Client SDKs (`client-java`)](#java-client-sdks-client-java)
  - [RFID & Hardware Integration (`rfid-java`)](#rfid--hardware-integration-rfid-java)
- [Security & Communication Flows](#security--communication-flows)
  - [Mutual TLS & Certificate Issuance Flow](#mutual-tls--certificate-issuance-flow)
  - [Event & Message Flow](#event--message-flow)
- [Progressive Ecosystem Roadmap](#progressive-ecosystem-roadmap)
- [Documentation & Development](#documentation--development)

---

## Vision & Key Objectives

Traditional library technology is frequently fragmented across proprietary, monolithic systems that demand heavy upfront investments, high ongoing licensing fees, and complex network setups. This creates significant barriers, particularly for small community and branch libraries with constrained IT resources.

Open Library Connect addresses these challenges through:

- **Vendor Independence & Open Standards**: Eliminating reliance on single-vendor hardware and software bundles by providing open protocols and modular components.
- **Hardware & Digital Convergence**: Seamlessly linking physical peripherals (RFID gates, barcode scanners, circulation desks, self-service kiosks) with digital reading rooms, digital signage, and library catalogs.
- **Minimal Network Overhead**: Utilizing WebSocket-based communication to operate smoothly over standard outbound connections without requiring complex VPNs, fixed public IPs, or firewall reconfigurations.
- **Zero-Trust Security via mTLS**: Enforcing cryptographic identity verification and fine-grained access control across all clients and communication channels.
- **Democratized Access for All Library Sizes**: Enabling small and rural libraries to deploy the same enterprise-grade capabilities as large university networks with minimal operational complexity.

---

## System Architecture

### Ecosystem Overview Diagram

```mermaid
graph TB
    subgraph "Identity & Trust Authority"
        MV["Minivault PKI<br/>(Certificate Authority)"]
    end

    subgraph "Core Communication Backbone"
        WSB["wsbroker<br/>(WebSocket Message Broker)"]
    end

    subgraph "Physical & Peripheral Layer"
        RFID["RFID Readers & Gates"]
        BC["Barcode Scanners"]
        DESK["Staff Circulation Desks"]
        SS["Self-Service Stations"]
    end

    subgraph "Digital Display & Reading Room Layer"
        DS["Controllable Screens / Signage"]
        DRR["Digital Reading Rooms"]
        KIOSK["Interactive Information Kiosks"]
    end

    subgraph "Backend Catalogs & Management Systems"
        LMS["ILS / LMS<br/>(Library Management Systems)"]
        CAT["Online Catalogs & Discovery (OPAC)"]
        REPO["Digital Repositories & Media Archives"]
    end

    %% Identity provisioning
    MV -.->|"Issues mTLS Certificates"| RFID
    MV -.->|"Issues mTLS Certificates"| BC
    MV -.->|"Issues mTLS Certificates"| DESK
    MV -.->|"Issues mTLS Certificates"| SS
    MV -.->|"Issues mTLS Certificates"| DS
    MV -.->|"Issues mTLS Certificates"| DRR
    MV -.->|"Issues mTLS Certificates"| KIOSK
    MV -.->|"Issues mTLS Certificates"| WSB
    MV -.->|"Issues mTLS Certificates"| LMS

    %% WebSocket mTLS Connections
    RFID ===|"mTLS / WebSockets"| WSB
    BC ===|"mTLS / WebSockets"| WSB
    DESK ===|"mTLS / WebSockets"| WSB
    SS ===|"mTLS / WebSockets"| WSB
    DS ===|"mTLS / WebSockets"| WSB
    DRR ===|"mTLS / WebSockets"| WSB
    KIOSK ===|"mTLS / WebSockets"| WSB
    LMS ===|"mTLS / WebSockets"| WSB
    CAT ===|"mTLS / WebSockets"| WSB
    REPO ===|"mTLS / WebSockets"| WSB
```

### Core Architectural Layers

1. **Physical & Peripherals Layer**:

   - Hardware components such as RFID checkout/check-in gates, handheld and tabletop barcode readers, staff circulation desks, and self-service return/borrow stations.
   - Microservices and edge clients interface with local hardware and dispatch/receive standardized events via client libraries.
2. **Visual & Digital Presentation Layer**:

   - Centrally and dynamically controlled display panels, digital notice boards, and digital reading room terminals.
   - Provides real-time information, room availability, highlighted catalog items, and interactive digital browsing experiences.
3. **Core Message & Security Layer**:

   - **`wsbroker`**: Central WebSocket routing engine ensuring reliable, bidirectional, low-latency messaging.
   - **`minivault`**: Internal lightweight Public Key Infrastructure (PKI) issuing and verifying short- or long-lived X.509 certificates to authenticate devices and enforce topic-level authorization.
4. **Integration & Catalog Layer**:

   - Connectors for Integrated Library Systems (ILS / LMS), Open Public Access Catalogs (OPAC), repositories, and external patron authentication providers.

---

## Core Components & Repositories


| Component             | Repository                                                                                           | Language | Description                                                                                                                                |
| :-------------------- | :--------------------------------------------------------------------------------------------------- | :------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| **`wsbroker`**        | [wsbroker on GitLab](https://gitlab.switch.ch/ub-unibas/library-infrastructure/wsbroker)             | Go       | Central WebSocket broker routing messages between hardware clients, backend services, and displays over encrypted connections.             |
| **`wsbrokerclient`**  | [wsbrokerclient on GitLab](https://gitlab.switch.ch/ub-unibas/library-infrastructure/wsbrokerclient) | Go       | Official Go client library for connecting services and devices to `wsbroker` with automated reconnection and channel subscription handling. |
| **`minivault`**       | [minivault on GitLab](https://gitlab.switch.ch/ub-unibas/cloudservices/minivault)                    | Go       | Lightweight micro-CA service providing automated certificate lifecycle management and mTLS credentials for fine-grained authorization.     |
| **`minivaultclient`** | [minivaultclient on GitLab](https://gitlab.switch.ch/ub-unibas/cloudservices/minivaultclient)        | Go       | Go client library for interacting with `minivault`, handling automated certificate retrieval, storage, and renewal.                         |
| **`client-java`**     | [client-java on GitHub](https://github.com/Open-LibraryConnect/client-java)                          | Java     | Java client libraries for `minivault` and `wsbroker` with automated X.509 certificate rotation (`certloader`) and WebSocket communication. |
| **`rfid-java`**       | [rfid-java on GitHub](https://github.com/Open-LibraryConnect/rfid-java)                              | Java     | Hardware integration suite and `rfid-headless` background daemon for FEIG RFID readers, ISO 28560-2 tag processing, and OLC event routing.|

### Communication Backbone (`wsbroker` & `wsbrokerclient`)

The `wsbroker` is the central nervous system of the Open Library Connect architecture:

- **WebSocket Protocol**: Establishes persistent, full-duplex communication channels over standard ports (80/443).
- **Firewall & NAT Friendly**: Since connections originate outbound from edge devices to the broker, libraries require no dedicated static IP addresses, VPN tunnels, or inbound firewall port forwarding.
- **Channel-based Subscriptions**: Clients subscribe and publish only to authorized message channels (e.g., circulation events, display updates, sensor telemetry).

### Security & Identity Infrastructure (`minivault` & `minivaultclient`)

Security is maintained via cryptographic zero-trust principles:

- **Mutual TLS (mTLS)**: Every client authenticates itself with an X.509 client certificate, while validating the server's identity.
- **Fine-Grained Permissions**: Certificate subjects and extensions encode client identities and authorized channels, preventing unauthorized device spoofing or eavesdropping.
- **Automated Lifecycle**: The `minivaultclient` takes care of initial bootstrapping and automated certificate renewal without manual operator intervention.

### Java Client SDKs (`client-java`)

The [`client-java`](https://github.com/Open-LibraryConnect/client-java) repository provides native Java libraries for integrating JVM-based applications, services, and hardware controllers into Open Library Connect:

- **`minivaultclient`**: Java client library for requesting and renewing certificates and CA bundles from the MiniVault PKI service.
- **`certloader`**: Dynamic X.509 certificate and trust manager supporting automated certificate rotation without JVM restarts.
- **`wsbrokerclient`**: Asynchronous WebSocket, REST, and NTP client library with auto-reconnection, typed event routing, and mTLS support.

### RFID & Hardware Integration (`rfid-java`)

The [`rfid-java`](https://github.com/Open-LibraryConnect/rfid-java) repository provides hardware integration tools for library RFID management:

- **`rfid-headless`**: Autonomous background daemon (Windows, Linux, Raspberry Pi) interfacing with FEIG electronic RFID readers and dispatching real-time tag events directly to the OLC WebSocket broker.
- **`rfid-core`**: Core library for FEIG SDK Gen3 reader control and ISO 28560-2 (Finnish Data Model) tag decoding and encoding.
- **`rfid-inventory`**: Desktop GUI application for tag inspection, inventory audits, and hardware diagnostics.

---

## Security & Communication Flows

### Mutual TLS & Certificate Issuance Flow

```mermaid
sequenceDiagram
    autonumber
    participant Client as Peripheral / Display / Service Client
    participant MV as Minivault (CA Service)
    participant WSB as wsbroker (Message Broker)

    Note over Client,MV: Automated Certificate Enrollment
    Client->>MV: Request client certificate (CSR / credentials)
    MV-->>Client: Issue signed X.509 client certificate & CA chain

    Note over Client,WSB: Secure WebSocket Handshake
    Client->>WSB: Initiate WebSocket connection over TLS (mTLS handshake)
    WSB->>Client: Present server certificate
    Client->>WSB: Present client certificate (from Minivault)
    WSB->>WSB: Verify client certificate & extract identity / permissions
    WSB-->>Client: TLS connection established & upgrade to WebSocket

    Note over Client,WSB: Authenticated Communication
    Client->>WSB: Subscribe / Publish to authorized channels
    WSB-->>Client: Stream event messages
```

### Event & Message Flow

```mermaid
sequenceDiagram
    autonumber
    participant RFID as Self-Service Desk / RFID Reader
    participant WSB as wsbroker
    participant Backend as Library Backend (ILS / LMS)
    participant Display as Digital Reading Room Display

    RFID->>WSB: Publish Event: Item checked out (Item ID, Patron ID)
    WSB->>Backend: Forward Item Checkout Event
    Backend->>Backend: Update Catalog / Circulation Database
    Backend->>WSB: Publish Status Update (Success confirmation & patron balance)
    WSB->>RFID: Deliver Confirmation to Self-Service Station
  
    opt Dynamic Display Notification
        WSB->>Display: Push Display Event (e.g., room occupancy update or curated recommendation)
        Display->>Display: Render updated screen content
    end
```

---

## Progressive Ecosystem Roadmap

Open Library Connect is designed for continuous, modular expansion. Upcoming extensions and integrations include:

1. **Library Operational Components**:
   - Advanced automated book drop and sorting systems.
   - Inventory tracking and RFID handheld scanner synchronization.
   - Access control gates and occupancy monitoring modules.
2. **Display & Digital Interaction Modules**:
   - Digital reading room reservation and interactive viewer clients.
   - Dynamic signage for public announcements, event calendars, and book recommendations.
   - Wayfinding and catalog search stations for library patrons.
3. **Multi-Catalog & Cloud Connectors**:
   - Direct connectors for open-source library systems (Koha, FOLIO) and proprietary legacy ILS systems.
   - Federation tools for regional inter-library loan and resource sharing.
