# OT Network Architecture

## Project context

This document describes the network architecture created for the fictional **Solby Vandforsyning** case as part of my IT/OT cybersecurity elective.

The network was built in Cisco Packet Tracer. The design uses the Purdue Model as inspiration to organise systems according to their function. It is a simplified study model, not a complete industrial control system or a real water utility network.

## Network topology

The simulated environment contains four main network areas:

- **IT:** Administrative client devices.
- **DMZ:** A separate network area containing a server.
- **Waterworks OT:** Systems representing monitoring and control at the waterworks.
- **Pump Station OT:** OT systems representing the pump station.

The topology below shows the network areas, devices and connections in the simulation.

![Water Supply Network Topology](./images/01A_OT_Topologi.png)

## Purdue Model in the simulation

The Purdue Model was used to organise the devices according to their role in the simulated environment.

| Purdue level | Systems represented in the project | Main function |
|---|---|---|
| Level 0 – Process | Sensors and process equipment | Represent physical measurements and process equipment |
| Level 1 – Basic control | PLCs | Represent control of the water supply process |
| Level 2 – Supervisory control | HMIs | Represent operator monitoring and interaction |
| Level 3 – Site operations | Historian | Represents collection of operational data |
| Level 3.5 – Industrial DMZ | DMZ server and network area | Separate network area between IT and OT |
| Level 4 – Enterprise IT | Administrative IT clients | Represent normal office and administrative systems |

The Pump Station OT area in the model contains PLC and HMI functions, while the Waterworks OT area includes process representation, PLC, HMI and Historian functions.

## Network areas and addressing

The simulated network uses separate IPv4 subnets for the main areas:

| Network area | Subnet | Example device or role |
|---|---|---|
| IT | 192.168.10.0/24 | IT client |
| DMZ | 192.168.20.0/24 | DMZ server |
| Waterworks OT | 192.168.30.0/24 | PLC, HMI and Historian |
| Pump Station OT | 192.168.40.0/24 | Pump Station PLC and HMI |

The separate subnets provide a structure for controlling communication between the network areas. In the simulation, routers connect the network areas and ACLs are used to control selected traffic.

## Main network components

The architecture includes the following types of components:

- **IT clients:** Represent administrative workstations.
- **DMZ server:** Represents a server placed in a separate network area between IT and OT.
- **PLC:** Represents a controller used for process control.
- **HMI:** Represents the operator interface for monitoring and interaction.
- **Historian:** Represents a system that collects operational data.
- **Sensors and process equipment:** Represent field-level measurements and process functions.
- **Switches and routers:** Provide connectivity between devices and network areas.

## Why the network is divided into zones

The network is divided into separate areas to create boundaries between administrative IT systems and operational technology.

The design also separates the Waterworks OT network from the Pump Station OT network. This makes it possible to define and test which communication paths are allowed.

In this project, ACLs were configured on routers to:

- Block selected traffic from the IT subnet to the Waterworks OT and Pump Station OT subnets.
- Allow a specific communication path from the Historian to the Pump Station OT subnet.
- Block other traffic from the Waterworks OT subnet to the Pump Station OT subnet according to the configured ACL rules.

The actual ACL rules and test results are documented in [Network Segmentation and Access Control](./network-segmentation.md).

## Limitations

- The architecture is a simplified Cisco Packet Tracer model.
- The Purdue levels are used as a way to organise the simulated devices; the model does not represent every function or layer found in a real industrial environment.
- The diagram and device roles describe the study case. They should not be interpreted as documentation of a real water utility.
- The architecture diagram shows the intended network structure. The ACL tests provide evidence only for the specific communication paths that were tested.

## What I learned

This project helped me understand how the different parts of an OT environment relate to each other, from sensors and PLCs to HMIs, Historian systems and enterprise IT.

I also learned that network architecture is an important starting point for OT cybersecurity. Before applying security controls, it is necessary to understand the purpose of the systems, how they are connected and which communication paths are needed.
