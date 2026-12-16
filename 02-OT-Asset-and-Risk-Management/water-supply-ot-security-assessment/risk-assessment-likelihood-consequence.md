# Supplementary OT Risk Assessment – Likelihood × Consequence

## Purpose and relationship to the original assessment

This document contains a **supplementary risk assessment** of the fictional water supply company **Solby Vandforsyning**. It uses the Likelihood × Consequence method discussed in the IT Security Governance course.

It is a later academic extension of the original elective project. It does **not** replace or modify the original DREAD assessment in [risk-assessment.md](risk-assessment.md). The original project used DREAD, while this document applies a separate 5 × 5 risk method to the same general study case.

The assessment is based on the fictional network model built in Cisco Packet Tracer, the existing asset inventory, the original risk scenarios, and the subsequent review of the network design and ACL configuration.

> **Important:** Solby Vandforsyning is fictional. The scores are provisional academic assessments based on stated assumptions. They are not measured probabilities or a validated risk assessment for a real water utility.

## Assessment method

Risk is assessed by multiplying Likelihood by Consequence:

**Risk score = Likelihood × Consequence**

Both likelihood and consequence are scored on a scale from 1 to 5. The resulting score is between 1 and 25.

- **Likelihood** concerns how likely the defined event is to occur.
- **Consequence** concerns the impact if the defined event occurs.

The course material describes five levels of societal consequence:

| Level | Consequence |
|---:|---|
| 1 | Negligible / minimal |
| 2 | Limited |
| 3 | Significant |
| 4 | Severe |
| 5 | Critical / systemic |

The consequence score must reflect the impact of the specific event being assessed. For example, gaining access to an OT network does not automatically mean that an attacker can manipulate industrial equipment or cause a critical disruption.

The scores in this document are based on the scenario boundaries and assumptions described for each risk. They should be revisited if further technical information becomes available.

## Risk overview

| Risk ID | Defined event | Likelihood | Consequence | Risk score |
|---|---|---:|---:|---:|
| R-01 | An attacker moves from the IT network into the OT network and obtains unauthorised OT network access. | 3 | 3 | **9/25** |
| R-02 | An attacker with access to the OT network obtains access to PLC/HMI systems and attempts to manipulate industrial processes. | 3 | 5 | **15/25** |
| R-03 | An attacker compromises the Historian in Waterworks OT and attempts to use its permitted communication path to reach Pump Station OT. | 4 | 5 | **20/25** |

These scores are provisional. The scenarios have different starting conditions, which must be considered when comparing their likelihood scores.

---

## R-01 – Unauthorised access to the OT network

### Risk scenario

An attacker compromises an employee's IT account and gains access to the IT network. The attacker then attempts to move from IT into the OT network and obtains unauthorised network access.

The scenario ends at unauthorised access to the OT environment. It does not assume that the attacker has also gained control of a PLC or HMI.

### Likelihood: 3/5

The likelihood is assessed as 3 because an IT account can be compromised, and an attacker with access to the IT network may investigate routes and connections towards OT. However, the attacker must pass additional network and access controls.

The Packet Tracer model includes ACL rules intended to block direct traffic from the IT subnet to the Waterworks OT and Pump Station OT subnets. These controls reduce the available paths, but the simplified simulation does not establish that every possible route or access method is prevented.

### Consequence: 3/5

The consequence is assessed as 3 because unauthorised access to the OT network can expose information about the OT environment and create opportunities for further attacks. However, network access alone does not demonstrate that the attacker can access or manipulate PLCs, HMIs, or physical processes.

A higher consequence would require a scenario in which the attacker gains further access or influence over critical systems. That is assessed separately in R-02.

### Risk score

**3 × 3 = 9/25**

---

## R-02 – Unauthorised manipulation of PLC and HMI systems

### Risk scenario

An attacker already has access to the OT network and attempts to obtain access to PLC or HMI systems. The attacker then attempts to change PLC programs, process values, setpoints, or HMI information in a way that can affect industrial operations.

The initial compromise of the IT network or the initial move into OT is outside the scope of this risk. The focus is on the protection of industrial systems and components after the attacker has reached the OT network.

### Likelihood: 3/5

The likelihood is assessed as 3 because access to the OT network does not automatically provide access to PLCs or HMIs. The attacker's ability to proceed depends on controls such as:

- User accounts, permissions, and access control.
- Network restrictions between OT components.
- Protection of engineering workstations.
- Controls over supplier and remote access.
- Monitoring and review of unauthorised changes.

The detailed configuration of all these controls has not been verified in the fictional environment. The score is therefore provisional.

### Consequence: 5/5

The consequence is assessed as 5 if an attacker succeeds in manipulating PLC control logic or process values in a way that affects critical operations.

A PLC can control equipment such as pumps and valves. Unauthorised changes may therefore affect the physical process. Manipulation of an HMI may also mislead operators or reduce their ability to understand the actual process state.

Depending on the nature and extent of the manipulation, possible consequences could include disruption to pumping, water treatment, water supply, water quality, or employee safety. The score assumes that the manipulation has the potential to cause critical or systemic consequences; it does not mean that every PLC or HMI compromise would automatically have this impact.

### Risk score

**3 × 5 = 15/25**

---

## R-03 – Lateral movement from Waterworks OT to Pump Station OT

### Risk scenario

An attacker compromises the Historian in the Waterworks OT network and attempts to use its permitted communication path to reach systems in the Pump Station OT network.

The scenario specifically assumes that the Historian has already been compromised. It assesses the possibility of further movement from Waterworks OT to Pump Station OT, not the initial compromise of the Historian.

### Relevant network configuration

The Packet Tracer model contains these network areas:

| Network area / asset | IP address |
|---|---|
| Waterworks OT | 192.168.30.0/24 |
| Pump Station OT | 192.168.40.0/24 |
| Historian | 192.168.30.30 |

The ACL on R-OT-PS-01 permits traffic from Historian (192.168.30.30) to the entire Pump Station OT subnet (192.168.40.0/24). Other traffic from the Waterworks OT subnet to the Pump Station OT subnet is denied by a subsequent rule.

This means that the ACL provides a restriction between the two OT network areas, but it also creates an explicitly permitted communication path from the Historian to the whole Pump Station OT subnet.

The permitted path does not by itself prove that the Historian can control or compromise PLCs or HMIs. Host-level controls, application permissions, protocols, services, and authentication may provide additional restrictions.

### Likelihood: 4/5

The likelihood is assessed as 4 under the stated assumption that the Historian has already been compromised.

The reason is that the current ACL explicitly permits the Historian to communicate with the entire Pump Station OT subnet. This gives an attacker operating through the compromised Historian a permitted network path towards that zone.

The score does not mean that compromise of Pump Station OT is certain. It reflects the relatively open network path in the simulated configuration and the need to verify additional controls on the destination systems.

### Consequence: 5/5

The consequence is assessed as 5 if the attacker can use the permitted path to gain further access and influence critical PLC or HMI systems in Pump Station OT.

Successful manipulation of pump control or other critical functions could affect pumping operations and the wider water supply. Potential consequences may include disruption to water supply, water quality, and employee safety.

The consequence score assumes that the attacker achieves this further level of influence. Network reachability alone does not establish that these consequences will occur.

### Risk score

**4 × 5 = 20/25**

---

## Overall observations

The supplementary assessment highlights three different security boundaries:

1. **IT-to-OT boundary:** R-01 considers whether an attacker can obtain unauthorised access to the OT network.
2. **Protection of OT components:** R-02 considers whether an attacker who already has OT network access can manipulate PLC or HMI systems.
3. **Segmentation within OT:** R-03 considers whether an attacker using a compromised Historian can move towards the Pump Station OT network through the permitted ACL path.

The scenarios may form parts of a wider attack chain, but they assess different events. Their likelihood scores are conditional on different starting points. In particular, R-03 assumes that the Historian has already been compromised, while R-01 includes the path from an initially compromised IT account towards OT.

The highest score in this supplementary assessment is R-03 (20/25). This reflects the permitted communication path from the Historian to the entire Pump Station OT subnet in the Packet Tracer model. It should be treated as a reason to review and further restrict the rule, not as proof that Pump Station OT can be compromised.

## Potential security improvements

The assessment points to the following areas for further review:

- Continue to restrict and verify communication between IT, DMZ, and OT.
- Apply least privilege and role-based access control to PLC, HMI, and engineering access.
- Restrict Historian communication to only the specific destination systems, protocols, and services that are required.
- Consider placing the Historian in a separate, appropriately controlled network zone, based on actual data flows and operational requirements.
- Monitor network communication and changes to important OT systems.
- Review remote and supplier access.
- Maintain controlled backups and version history for PLC programs and configurations.

These are recommendations for further work. They should not be interpreted as controls that have all been implemented or verified in the simulation.

## Limitations

- Solby Vandforsyning is a fictional study case.
- The network is a simplified Cisco Packet Tracer simulation, not a complete industrial control system.
- The likelihood and consequence scores are provisional assessments based on the defined scenarios and assumptions.
- The configuration and effectiveness of all endpoint, application, identity, and operational controls have not been verified.
- A permitted network connection does not automatically provide the ability to manipulate a destination system.
- The assessment does not constitute a complete threat analysis, validated risk acceptance process, or real-world security assessment.
- The 5 × 5 assessment is supplementary and separate from the original DREAD assessment.

## What I learned

This supplementary assessment helped me distinguish between gaining access to a network, gaining access to industrial components, and being able to influence a physical process.

It also showed why risk scenarios need clear boundaries. Likelihood and consequence should be assessed against the specific event being described, including any assumptions about what the attacker has already compromised.

---

*Method: Likelihood × Consequence, 5 × 5, based on the course material for IT Security Governance. This is a supplementary assessment and does not replace the original DREAD assessment.*
