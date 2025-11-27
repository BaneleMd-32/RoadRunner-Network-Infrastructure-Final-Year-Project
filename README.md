RoadRunner Courier Services – Network Infrastructure Project

This repository contains the full network infrastructure design for RoadRunner Courier Services' new depot in Port Elizabeth, including: Logical & physical topologies, Network services configuration, Security and segmentation, High-availability mechanisms, VoIP communication setup, and VPN connectivity to the Johannesburg main office. This project demonstrates enterprise-level networking aligned with CCNA Enterprise, modern security practices, and scalable design suitable for future company expansion.

Project Overview

RoadRunner Courier Services required a secure, scalable, and fully interconnected network for their operations, which include: Administrative offices, Warehouse environment, Internet café, Access control systems, VoIP communication, Surveillance (CCTV), Centralised servers, and VPN connectivity to HQ. This network was designed to ensure reliability, security, and efficient performance for day-to-day operations.

Topologies

Refer to the Repository.




Implemented Technologies & Protocols
1. VLAN Segmentation

Users, VoIP phones, servers, surveillance, and guest WiFi all operate in isolated VLANs. This improves network performance and security. Inter-VLAN routing is handled on Layer 3 devices.

2. OSPF (Open Shortest Path First)

Used as the dynamic routing protocol across the network. Provides fast convergence, scalability, and optimal path selection.

3. EtherChannel

Implemented on switch uplinks for redundancy and increased bandwidth. Supports LACP (802.3ad) or PAgP depending on hardware. Prevents single points of failure.

4. FHRP (First-Hop Redundancy Protocol)

HSRP, VRRP, or GLBP used to ensure default gateway redundancy, allowing the network to remain reachable even if one router fails.

5. STP (Spanning Tree Protocol)

Prevents Layer 2 loops. Rapid-PVST+ used for fast convergence. PortFast and BPDU Guard enabled on access ports to protect the network.

6. DHCP Services

Central DHCP server provides addressing for all VLANs. DHCP Relay (IP Helper) configured on Layer 3 interfaces to forward requests.

7. SSH Remote Management

SSH v2 enabled for secure remote access. Telnet disabled. RSA keys used for encrypted management access.

8. ACL Security Policies

ACLs used to restrict inter-VLAN access, block unnecessary traffic to servers, secure VoIP systems, and allow only essential communication (SIP, RTP, management).

9. VPN – Site-to-Site Connectivity

A secure IPSec VPN connects the Port Elizabeth depot to the Johannesburg HQ, enabling secure dispatch communication, centralised monitoring, and remote server access.

10. VoIP Calling Configuration

SIP-based VoIP implemented. Voice VLAN with QoS configured. Phones auto-provision through DHCP Option 150. Smooth communication between offices and warehouse.

11. Wireless Configuration

Corporate and Guest WiFi SSIDs created. WPA2/WPA3 security. Guest network fully isolated from LAN. Internal users authenticated through central system.

Tools Used

Cisco Packet Tracer / GNS3, Draw.io / Lucidchart, GitHub, and Markdown.
