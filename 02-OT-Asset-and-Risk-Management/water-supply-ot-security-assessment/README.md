# OT Cybersecurity Assessment – Water Supply Simulation

## Project overview

This project was completed as part of my IT/OT cybersecurity elective. I used a fictional water supply company called **Solby Vandforsyning** to explore how network segmentation can help reduce cybersecurity risks in an OT environment.

The project was built and tested in **Cisco Packet Tracer**. It gave me the opportunity to work with a simple OT network, identify important assets and risks, and test selected network access rules.

> **Important:** Solby Vandforsyning is a fictional case. The network is a simplified simulation and does not represent a real water supply or a complete industrial control system.

## Project goals

The main goals were to:

- Understand how IT and OT networks can be separated.
- Build a simple network model for a water supply.
- Use the Purdue Model and ideas from IEC 62443 as part of the network design.
- Identify important OT assets and possible security risks.
- Configure and test Access Control Lists (ACLs) to control traffic between network areas.

## Project documentation

The project is documented in the following files:

| Document | Description |
|---|---|
| [OT Network Architecture](./ot-architecture.md) | Overview of the simulated network zones, Purdue levels, devices and connections. |
| [Asset Inventory](./asset-inventory.md) | Overview of the identified IT and OT assets, their functions, network areas and available information. |
| [Security Recommendations](./security-recommendations.md) | Proposed security measures linked to the risks identified in the study case. |
| [Risk Assessment](./risk-assessment.md) | Assessment of the main cybersecurity risks identified in the fictional water supply environment. |
| [Network Segmentation and Access Control](./network-segmentation.md) | ACL configuration, network access rules, verification tests and their limitations. |

## The simulated water supply

The network topology below shows the simulated water supply network created in Cisco Packet Tracer.

![Water Supply Network Topology](./images/01A_OT_Topologi.png)



The fictional company consists of two locations:

- **Waterworks:** Treats the water and contains parts of the OT environment.
- **Pump station:** Helps move water through the supply system.

The model includes examples of common IT and OT equipment, such as:

- PLCs, used to control processes.
- HMIs, used to monitor and operate equipment.
- A Historian, used to collect operational data.
- A water level sensor, used to represent a process measurement.
- IT workstations for normal office tasks.

The network is divided into four areas:

| Network area | Purpose |
|---|---|
| IT | Office network |
| DMZ | Separate network area between IT and OT |
| Waterworks OT | OT systems at the waterworks |
| Pump Station OT | OT systems at the pump station |

## Network segmentation

I created the network model in Cisco Packet Tracer and used router ACLs to control which network areas could communicate.

The aim was to limit unnecessary traffic and prevent direct access from the IT network and the DMZ to selected OT systems.

The project also included communication between the Historian in the Waterworks OT network and systems in the Pump Station OT network.

## Risk assessment

I identified three main risks in the simulated environment:

1. **Unauthorised access from IT to OT:** An attacker could gain access to systems used to monitor or control water supply processes.
2. **Compromise of PLC or HMI devices:** This could affect the control or monitoring of the process.
3. **Weak control of communication between OT networks:** If one device or network area was compromised, the issue could affect other parts of the OT environment.

Network segmentation and ACL rules were considered relevant security measures. The project also identified the need for other measures, such as access control, monitoring and regular security reviews.

## Testing and results

I used ping tests from an IT workstation to check communication with selected OT addresses.

- The tests to 192.168.30.10 and 192.168.40.20 were unsuccessful, with 100% packet loss.
- A ping test to the DMZ server was successful (4 out of 4).
- Tests from the DMZ to selected OT systems were unsuccessful (0 out of 4).
- A ping test from the Historian (192.168.30.30) to the pump station was successful (4 out of 4).
- I also used the Cisco command 'show access-lists' to check whether the ACL rules had matched traffic.

One communication rule was configured but did not receive a separate negative test. This is a known limitation of the project and should not be treated as fully verified.

## Tools and concepts

- Cisco Packet Tracer
- Router Access Control Lists (ACLs)
- Ping tests
- show access-lists
- Purdue Model
- IEC 62443 concepts
- OT asset management and risk assessment

## Limitations

This was a study project in a simulated environment. Packet Tracer does not represent a complete industrial OT environment or a physical SCADA installation.

The tests only show the results of the selected communication checks in the simulation. They do not prove that a real water supply network would be secure.

The project also showed me that network segmentation is only one part of OT security. Access control, monitoring and regular security reviews are also important.

## What I learned

Through this project, I improved my understanding of how OT systems, network architecture and cybersecurity risks are connected.

I also learned that it is important to:

- Understand the assets before assessing risks.
- Control communication between network areas.
- Test security rules instead of only assuming they work.
- Record test results and limitations clearly.
- Combine technical security measures with risk management.

## Sources

The project used the following material as a technical basis:

- K. Stouffer et al., *Guide to Operational Technology (OT) Security*, NIST SP 800-82 Rev. 3, 2023.
- Siemens, *Cybersecurity for the Water and Wastewater Industry*.
- Industrial Defender, *IEC 62443 Zones and Conduits for OT Network Segmentation*.

These sources supported the study work. The network model, tests and risk identification were part of my own elective project.
