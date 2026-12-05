<div align="center">

# Open Library Connect (OLC)

**Open, secure, and vendor-independent infrastructure modernizing library ecosystems.**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Go](https://img.shields.io/badge/Go-1.27+-00ADD8?logo=go&logoColor=white)](https://golang.org)
[![Java](https://img.shields.io/badge/Java-25+-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org)
[![Security](https://img.shields.io/badge/Security-mTLS%20Zero--Trust-success)](https://github.com)
[![Architecture](https://img.shields.io/badge/Architecture-Event--Driven-orange)](https://github.com)

</div>

---

### 🏛️ About Open Library Connect

**Open Library Connect (OLC)** is a vendor-independent, open-source initiative designed to bridge physical hardware, digital signage, interactive reading rooms, and library management systems into a unified, secure, and extensible real-time network.

Our mission is to eliminate costly proprietary vendor lock-in, streamline daily library operations, and provide both small community libraries and large university networks with modern, enterprise-grade infrastructure.

---

### ✨ Key Capabilities

* **🔒 Zero-Trust Security via mTLS**: Every device, screen, and backend service authenticates with X.509 certificates managed dynamically via automated PKI.
* **🌐 Firewall & NAT Friendly**: WebSocket-based communication initiates outbound connections over standard web ports (80/443), requiring no complex VPNs or fixed public IPs.
* **⚡ Real-Time Event Routing**: Low-latency, channel-based pub/sub architecture connecting peripherals and management systems.
* **🧩 Modular & Extensible**: Seamless integration with RFID gates, barcode scanners, self-service kiosks, dynamic displays, and ILS/LMS backends.
* **🌱 Open Source & Standards-Based**: Built entirely on open protocols and FOSS under the Apache-2.0 license.

---

### 🏗️ Architecture Overview

```mermaid
graph TB
    subgraph Trust["🔐 Trust Authority"]
        MV["Minivault PKI<br/>(Automated CA)"]
    end

    subgraph Core["⚡ Messaging Backbone"]
        WSB["wsbroker<br/>(WebSocket Message Broker)"]
    end

    subgraph Peripherals["📟 Physical & Edge Devices"]
        RFID["RFID Gates & Scanners"]
        BC["Barcode Readers"]
        DESK["Circulation Desks & Kiosks"]
    end

    subgraph Displays["🖥️ Presentation & Digital Rooms"]
        DS["Dynamic Signage Screens"]
        DRR["Digital Reading Rooms"]
    end

    subgraph Backends["📚 Catalogs & Management"]
        LMS["ILS / LMS Backends"]
        OPAC["Online Public Access Catalogs"]
    end

    %% Security Issuance
    MV -.->|"Issues mTLS Certs"| Peripherals
    MV -.->|"Issues mTLS Certs"| Displays
    MV -.->|"Issues mTLS Certs"| Backends
    MV -.->|"Issues mTLS Certs"| WSB

    %% Real-time Connections
    Peripherals ===|"mTLS / WebSockets"| WSB
    Displays ===|"mTLS / WebSockets"| WSB
    Backends ===|"mTLS / WebSockets"| WSB
```

---

### 📦 Core Ecosystem & Repositories

| Repository | Description | Tech Stack |
| :--- | :--- | :--- |
| **[`wsbroker`](https://gitlab.switch.ch/ub-unibas/library-infrastructure/wsbroker)** | High-performance WebSocket routing engine for bidirectional real-time messaging between edge devices and backends. | Go, WebSockets, mTLS |
| **[`wsbrokerclient`](https://gitlab.switch.ch/ub-unibas/library-infrastructure/wsbrokerclient)** | Official client library for integrating applications and hardware microservices with `wsbroker`. | Go |
| **[`minivault`](https://gitlab.switch.ch/ub-unibas/cloudservices/minivault)** | Lightweight micro-PKI service providing automated certificate lifecycle management and topic-level access control. | Go, X.509, mTLS |
| **[`minivaultclient`](https://gitlab.switch.ch/ub-unibas/cloudservices/minivaultclient)** | Go client library handling automated certificate retrieval, storage, and renewal against `minivault`. | Go |
| **[`client-java`](https://github.com/Open-LibraryConnect/client-java)** | Java client libraries for the OLC ecosystem (`minivaultclient`, `certloader`, `wsbrokerclient`) with dynamic certificate rotation and WebSocket communication. | Java, mTLS, WebSockets, REST |
| **[`rfid-java`](https://github.com/Open-LibraryConnect/rfid-java)** | Library RFID management suite, ISO 28560-2 tag processing, FEIG reader integration, and autonomous `rfid-headless` daemon. | Java, FEIG SDK Gen3, ISO 15693 / 28560-2 |

---

### 🚀 Getting Started & Contributing

We welcome contributions from library technologists, developers, and open-source enthusiasts!

* **Explore the Code**: Check out our repositories to see active development and components.
* **Report Issues & Ideas**: Open an issue in the respective repository to suggest improvements or report bugs.
* **Join the Community**: Help us build an open standard for library infrastructure across institutions.

---

<div align="center">
  <sub>Open Library Connect — Modern, open-source technology for connected libraries everywhere.</sub>
</div>
