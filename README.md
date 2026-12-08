# Enterprise Network Infrastructure & Server Configuration

A simulated multi-building enterprise network built in **Cisco Packet
Tracer**. The project demonstrates departmental network segmentation,
redundant gateway configuration, dynamic routing, and centralized
network services.

> **Project type:** Networking simulation / academic lab\
> **Tool:** Cisco Packet Tracer\
> **Focus areas:** VLANs, inter-VLAN routing, OSPF, HSRP, DHCP, DNS,
> HTTP, and network troubleshooting

## Project Overview

This project models an enterprise network connecting two buildings.
Departments such as Human Resources, Sales, and Finance are placed in
separate VLANs and subnets. A dedicated server VLAN hosts centralized
network services so that clients in both buildings can obtain network
configuration automatically, resolve hostnames, and access an internal
website.

The design also introduces gateway redundancy and dynamic routing to
improve availability and allow communication across the simulated
enterprise network.

## Objectives

-   Design a segmented enterprise network across two buildings.
-   Separate departmental and server traffic using VLANs.
-   Enable communication between VLANs using inter-VLAN routing.
-   Provide redundant default-gateway service using HSRP.
-   Advertise the server network through OSPF.
-   Centralize DHCP, DNS, and HTTP services.
-   Verify end-to-end connectivity between departments and buildings.

## Network Features

  -----------------------------------------------------------------------
  Feature                             Purpose
  ----------------------------------- -----------------------------------
  Departmental VLANs                  Separate Human Resources, Sales,
                                      and Finance traffic

  Server VLAN (VLAN 100)              Isolate centralized network
                                      services from user devices

  IEEE 802.1Q trunking                Carry multiple VLANs across
                                      switch-to-switch links

  Inter-VLAN routing                  Allow communication between
                                      different VLANs

  HSRP                                Provide a virtual default gateway
                                      with an active and standby
                                      multilayer switch

  OSPF                                Dynamically advertise and learn
                                      network routes

  Static IP addressing                Keep server and infrastructure
                                      addresses consistent

  DHCP                                Automatically assign client IP
                                      configuration

  DHCP relay (`ip helper-address`)    Forward DHCP requests from remote
                                      subnets to the centralized DHCP
                                      server

  DNS                                 Resolve internal hostnames to IP
                                      addresses

  HTTP                                Host an internal company website
  -----------------------------------------------------------------------

## High-Level Architecture

The simulated topology contains:

-   **Two buildings** connected through the enterprise network.
-   **Departmental networks** for Human Resources, Sales, and Finance.
-   **Access and multilayer switches** for VLAN connectivity and Layer 3
    routing.
-   **Redundant default gateways** using HSRP.
-   **OSPF-enabled routing** to distribute network reachability.
-   **A centralized server network** in VLAN 100.
-   **Client devices and a network printer** using appropriate
    addressing.

### Centralized server services

The server VLAN hosts:

1.  **DHCP server:** Provides department-specific address pools with IP
    address, subnet mask, default gateway, and DNS information.
2.  **DNS server:** Resolves an internal hostname to the web server's IP
    address.
3.  **HTTP server:** Hosts an internal company webpage accessible to
    clients across the network.

## Implementation Summary

### 1. Create the server VLAN

-   Created VLAN 100 and named it `servers`.
-   Reserved this VLAN for centralized DHCP, DNS, and HTTP services.

### 2. Configure trunk links

-   Allowed VLAN 100 across the required 802.1Q trunk links.
-   Preserved the existing departmental VLANs on those trunks.

### 3. Configure the server VLAN gateway

-   Assigned Layer 3 addresses to the multilayer switches for VLAN 100.
-   Configured HSRP to provide a virtual gateway with active and standby
    roles.

### 4. Connect and address the server

-   Configured the server-facing switch port as an access port in VLAN
    100.
-   Assigned the server a static IP address, default gateway, and DNS
    setting.

### 5. Advertise the server network through OSPF

-   Added the server VLAN network to the OSPF routing configuration.
-   Enabled the other parts of the simulated enterprise network to learn
    the route.

### 6. Configure DHCP and DHCP relay

-   Created separate DHCP scopes for the departmental subnets.
-   Configured DHCP relay using `ip helper-address` on the relevant
    Layer 3 interfaces so clients in remote subnets could reach the
    centralized DHCP server.

### 7. Configure DNS and HTTP

-   Configured an internal DNS record for the company website.
-   Enabled HTTP service and hosted an internal webpage.
-   Tested access using the hostname rather than only the server IP
    address.

## Verification and Testing

The completed lab should be validated with checks such as:

-   Confirm that client devices receive addresses from the correct DHCP
    scope.
-   Verify that clients have the expected subnet mask, default gateway,
    and DNS server.
-   Test reachability between departments and buildings.
-   Verify that the server VLAN is reachable from remote client
    networks.
-   Confirm that the internal hostname resolves through DNS.
-   Open the internal website from clients in both buildings.
-   Test the HSRP gateway failover behavior by simulating failure of the
    active multilayer switch.
-   Inspect routing information to confirm that OSPF advertises the
    required networks.

Useful Cisco IOS verification commands include:

``` text
show vlan brief
show interfaces trunk
show ip interface brief
show standby brief
show ip route
show ip ospf neighbor
show running-config
```

Useful end-device checks include:

``` text
ipconfig
ping <destination-ip>
ping <internal-hostname>
tracert <destination-ip>
```

Use only the commands supported by the device and Packet Tracer
environment. Record actual test results when documenting the project.

## Technologies and Concepts

-   Cisco Packet Tracer
-   Cisco IOS CLI
-   VLANs and IEEE 802.1Q trunking
-   Inter-VLAN routing
-   OSPF
-   HSRP
-   IPv4 addressing and subnetting
-   DHCP and DHCP relay
-   DNS
-   HTTP
-   Network connectivity testing and troubleshooting

## Skills Demonstrated

-   Enterprise network topology design
-   Departmental network segmentation
-   Switch and multilayer switch configuration
-   Dynamic routing and gateway redundancy
-   Centralized network service deployment
-   IP addressing and DHCP scope planning
-   End-to-end connectivity verification

## Repository Contents

Suggested repository structure:

``` text
enterprise-network-configuration/
├── README.md
├── packet-tracer/
│   └── enterprise-network.pkt
└── screenshots/
    ├── network-topology.png
    ├── vlan-configuration.png
    ├── routing-and-hsrp.png
    └── server-services.png
```

Add your actual Packet Tracer `.pkt` file and screenshots to the folders
above. Remove any example file names that you do not include.

## How to Explore the Project

1.  Install Cisco Packet Tracer.
2.  Clone or download this repository.
3.  Open the `.pkt` topology file in Cisco Packet Tracer.
4.  Inspect the topology, device configurations, VLANs, routing, and
    server services.
5.  Run the verification checks from client devices and network devices.

## Learning Outcome

This project provides practical exposure to how an enterprise network
can connect multiple departments and buildings while using segmentation,
redundant gateways, dynamic routing, and centralized network services.

------------------------------------------------------------------------

**Note:** This is a simulated network built in Cisco Packet Tracer. It
demonstrates networking concepts in a lab environment and should not be
represented as a production deployment.
