# 01 - The OSI Model & Data Encapsulation

The **OSI (Open Systems Interconnection)** model divides network communication into **7 layers**, helping engineers design networks and troubleshoot issues systematically.

## The 7 Layers (Top to Bottom)

| Layer | Name | PDU | Key Function | Common Protocols / Devices |
| :--- | :--- | :--- | :--- | :--- |
| **7** | Application | Data | User interface to network services | HTTP, HTTPS, DNS, FTP, SSH |
| **6** | Presentation | Data | Encryption, compression, formatting | TLS/SSL, JPEG, ASCII |
| **5** | Session | Data | Manages and terminates sessions | NetBIOS, RPC |
| **4** | Transport | Segment / Datagram | End-to-end delivery & port numbers | TCP, UDP |
| **3** | Network | Packet | Logical addressing & routing | IPv4, IPv6, ICMP, OSPF, **Routers** |
| **2** | Data Link | Frame | Physical addressing (MAC) & switching | Ethernet, 802.11, **Switches** |
| **1** | Physical | Bits | Transmits raw 1s and 0s over media | Cables, Fiber, Hubs, Radio waves |

## Data Encapsulation (Sender) vs. De-encapsulation (Receiver)
- **Encapsulation (Going Down: Layer 7 → Layer 1):** Each layer adds its own header (and Layer 2 adds a trailer/FCS) as data moves down to the wire.
- **De-encapsulation (Going Up: Layer 1 → Layer 7):** The receiving device strips off each header/trailer as the data moves back up to the application.

## Quick Memory Trick
- **Top to Bottom (7 → 1):** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
- **Bottom to Top (1 → 7):** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way
