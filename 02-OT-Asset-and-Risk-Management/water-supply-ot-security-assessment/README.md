# OT Cybersecurity Assessment – Water Supply Simulation

## About the project

I worked on this project as part of my IT/OT cybersecurity elective. I used a fictional water supply company called **Solby Vandforsyning** to learn more about OT networks, asset management, network segmentation and cybersecurity risks.

I built the network in **Cisco Packet Tracer**. This gave me a chance to work with a simple example of an OT environment, configure router ACLs and test some of the communication paths.

The project is a learning exercise. It does not represent a real water utility or a complete industrial control system.

## What I wanted to learn

During the project, I wanted to get a better understanding of:

- How IT and OT networks can be separated.
- How the Purdue Model can be used to organise systems by their function.
- Which assets are important in a small water supply environment.
- How ACLs can be used to control traffic between network areas.
- How network design and access paths can affect cybersecurity risks.

## Project documentation

I have documented the work in these files:

| Document | What it covers |
|---|---|
| [OT Network Architecture](./ot-architecture.md) | The network layout, zones, devices and how I used the Purdue Model. |
| [Asset Inventory](./asset-inventory.md) | The 14 assets included in the simulation and the information available about them. |
| [Network Segmentation and Access Control](./network-segmentation.md) | The ACL rules I configured, the tests I carried out and the limitations I found. |
| [Original DREAD Risk Assessment](./risk-assessment.md) | The DREAD assessment from the original elective project. |
| [Supplementary Likelihood × Consequence Assessment](./risk-assessment-likelihood-consequence.md) | A separate 5 × 5 assessment added later using the method from IT Security Governance. |
| [Security Recommendations](./security-recommendations.md) | Improvements I identified while working with the risks and network design. |

## The simulated water supply

The topology below shows the network I built in Cisco Packet Tracer.

![Water Supply Network Topology](./images/01A_OT_Topologi.png)

The fictional company has two locations:

- **Waterworks:** Represents the waterworks and some of its OT systems.
- **Pump Station:** Represents a separate pump station in the water supply network.

The simulation includes examples of IT and OT equipment:

- PLCs to represent process control.
- HMIs to represent operator monitoring and interaction.
- A Historian to represent collection of operational data.
- A sensor and an actuator to represent field equipment.
- IT workstations for office tasks.

I divided the network into four areas:

| Network area | Purpose |
|---|---|
| IT | Office network |
| DMZ | Separate network area between IT and OT |
| Waterworks OT | OT systems at the waterworks |
| Pump Station OT | OT systems at the pump station |

## Network segmentation and testing

I configured router ACLs to control selected traffic between the network areas.

I tested whether an IT workstation could reach selected OT addresses. Those tests were blocked. I also tested communication from the Historian to the Pump Station PLC, and that connection was allowed by the ACL.

The tests helped me see how rule order and specific exceptions affect network traffic. They also showed me that a successful ping only confirms the tested IP communication. It does not prove that an industrial service or process is secure.

One point I still need to consider is that the Historian is allowed to communicate with the whole Pump Station OT subnet. The ACL also contains a broad `permit ip any any` rule. These are limitations in the current simulation and areas where the rules could be made more specific.

The full configuration and test results are described in [Network Segmentation and Access Control](./network-segmentation.md).

## Risk assessment

The original elective project used the DREAD method to assess three risks. I have kept that assessment unchanged because it documents the method used in the original project.

I later added a separate assessment using Likelihood × Consequence (5 × 5), based on the method discussed in IT Security Governance. This second assessment is an academic extension; it was not the method used in the original elective project.

The three scenarios in the supplementary assessment are:

1. An attacker gets unauthorised access to the OT network from IT.
2. An attacker who already has access to OT tries to manipulate PLC or HMI systems.
3. An attacker compromises the Historian and tries to use its permitted connection to reach Pump Station OT.

The assessments are based on a fictional case and the information available in the simulation. The scores are provisional and should not be read as measured probabilities or as a real-world risk assessment.

The scores from the two methods are shown below. They use different scales and should not be compared directly.

| Risk | Original DREAD (1–10) | Supplementary Likelihood × Consequence (1–25) |
|---|---:|---:|
| R-01 – IT to OT access | 7.2 | 9/25 |
| R-02 – PLC/HMI manipulation | 7.4 | 15/25 |
| R-03 – Movement from Waterworks OT to Pump Station OT | 7.0 | 20/25 |

The supplementary scenarios have different starting assumptions. For example, R-03 assumes that the Historian has already been compromised. This should be kept in mind when reading the likelihood scores.

## Tools and concepts

- Cisco Packet Tracer
- Router Access Control Lists (ACLs)
- Ping tests and `show access-lists`
- Purdue Model
- IEC 62443 concepts
- OT asset inventory and risk assessment

## What I learned

This project helped me understand that OT security is not only about separating IT from OT. It is also important to look at communication inside the OT environment and consider what could happen if one component is compromised.

I also learned to check the actual test results instead of assuming that a configuration works as intended. There are still parts of the simulation that I would like to investigate further, especially the communication allowed from the Historian to the Pump Station network.

## Sources

The following material was used as background during the project:

- K. Stouffer et al., *Guide to Operational Technology (OT) Security*, NIST SP 800-82 Rev. 3, 2023.
- Siemens, *Cybersecurity for the Water and Wastewater Industry*.
- Industrial Defender, *IEC 62443 Zones and Conduits for OT Network Segmentation*.

These sources provided background for my work. The Packet Tracer model, configuration and tests were part of my elective project.
