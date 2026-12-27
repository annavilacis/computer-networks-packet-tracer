# Multi-Campus Network Design and Simulation

Academic project developed in the Computer Networks course of the Telecommunications Engineering degree at Pompeu Fabra University (UPF), during the 2023–2024 academic year.

The aim was to design and simulate a corporate network connecting three university campuses — Ciutadella (CIU), Comunicació (COM), and Mar (MAR) — using Cisco Packet Tracer. The project integrates network infrastructure, IPv4 addressing, static routing, VLAN segmentation, wireless access, and application-layer services.

## Network topology

![Final multi-campus network topology in Cisco Packet Tracer](images/network-topology.png)

The topology consists of three campus routers interconnected through a triangular backbone, central and departmental switches, wired and wireless end devices, and application servers. A separate private network at the Mar campus provides access to exam and patent servers.

## Network design and implementation

### Physical and data link layers

- Designed the physical deployment across the three campuses, including buildings, wiring closets, and racks.
- Designed the inter-campus backbone for Gigabit Ethernet connectivity, with a hub on the MAR–COM link as specified by the assignment.
- Organised end devices into departmental switches for students, teaching staff, management, and secretarial staff.
- Selected modular switch interfaces to meet the network requirements.
- Represented the first and last workstation of each department rather than simulating every required device.
- Configured two isolated VLANs in the private MAR network, one for exam resources and one for patent resources. Each VLAN contains one server and two workstations, using addresses from the private 192.168.1.0/29 range.
- Configured wireless access points in CIU and COM with WPA-PSK authentication.

### IPv4 addressing and routing

Designed an IPv4 subnetting scheme using variable-length subnet masks (VLSM), allocating address space according to campus size and inter-router link requirements.

| Network | Required computers | IPv4 subnet | Default gateway |
| --- | ---: | --- | --- |
| Ciutadella (CIU) | 224 | `10.5.1.0/24` | `10.5.1.1` |
| Comunicació (COM) | 145 | `10.5.2.0/24` | `10.5.2.1` |
| Mar (MAR) | 37 | `10.5.3.0/26` | `10.5.3.1` |

The campus LANs were sized for a total of 406 required computers. Point-to-point inter-router links use /30 subnets, providing two usable IPv4 addresses per link.

| Backbone link | IPv4 subnet |
| --- | --- |
| CIU – COM | `10.5.6.0/30` |
| CIU – MAR | `10.5.4.0/30` |
| MAR – COM | `10.5.5.0/30` |

Static routes were configured on the campus routers to enable inter-campus communication. The CIU router was configured through the Cisco command-line interface (CLI) using a workstation connected via a console cable.

### Network services

| Service | Campus | Implementation |
| --- | --- | --- |
| HTTP | COM | Configured a web server and customised its HTML home page. |
| FTP | CIU | Configured an authenticated file server and uploaded a text file using FTP commands. |
| DNS | MAR | Configured name resolution for the web and FTP services. |

DNS settings were also configured on end devices and the relevant servers to support access by hostname.

## Testing and verification

- Checked communication between workstations and servers belonging to the same VLAN.
- Used ICMP ping to investigate inter-campus connectivity and inspected router configurations.
- Accessed the FTP server from the command prompt, transferred a text file, and verified its presence using a directory listing.
- Tested access to the named web and FTP resources from the MAR campus using DNS.

The original lab report recorded intermittent packet loss (50% in one inter-campus ping test) and an FTP connection reset when attempting access through the simulated web browser. FTP access through the command prompt was demonstrated. These limitations are retained as part of the original academic project; complete end-to-end connectivity and production readiness are not claimed.

## Technologies and skills

- Cisco Packet Tracer
- Cisco CLI and console-based router configuration
- LAN and campus network design
- Ethernet switching and Gigabit backbone design
- IPv4 subnetting and VLSM
- Static routing
- VLAN segmentation
- Wireless networking and WPA-PSK
- HTTP, FTP, DNS, ICMP and network troubleshooting

## How to explore the project

1. Download `network-design-project.pkt`.
2. Open it in Cisco Packet Tracer.
3. Explore the logical and physical topologies, router and switch configurations, and server services.
4. Use Simulation mode or the end-device command prompt to examine packet flows and connectivity.

## Academic context

This project was completed collaboratively by Group 5 as part of the Computer Networks course at UPF, using a course-provided starter topology. It is an educational simulation, not an actual deployment of the university's network.
