# Supplementary OT Risk Assessment – Likelihood × Consequence

## Why I added this assessment

In my original IT/OT elective project, I used the DREAD method to assess three risks in the fictional water supply company **Solby Vandforsyning**. I have kept that original assessment in [risk-assessment.md](./risk-assessment.md).

I later wanted to look at the same case using the **Likelihood × Consequence** method from my IT Security Governance course. This document is a separate, supplementary assessment. It does not replace the original DREAD assessment or change the method used in the original project.

The assessment is based on the Cisco Packet Tracer network, the asset inventory, the original risk scenarios and the ACL configuration I tested.

> **Please note:** Solby Vandforsyning is fictional. The scores are my provisional assessments based on the information available in the study case. They are not measured probabilities and do not represent a validated assessment of a real water utility.

## How I used the method

I used the 5 × 5 method discussed in class:

**Risk score = Likelihood × Consequence**

Both values are scored from 1 to 5.

- **Likelihood** is how likely the defined event is to happen.
- **Consequence** is how serious the impact could be if that event happens.

The course material describes five levels of societal consequence:

| Level | Consequence |
|---:|---|
| 1 | Negligible / minimal |
| 2 | Limited |
| 3 | Significant |
| 4 | Severe |
| 5 | Critical / systemic |

When I assessed the risks, I tried to be clear about exactly what the attacker had already achieved. For example, getting access to an OT network is not the same as being able to change a PLC program or affect the physical process.

## Risk overview

| Risk ID | Scenario being assessed | Likelihood | Consequence | Score |
|---|---|---:|---:|---:|
| R-01 | An attacker moves from the IT network into OT and gets unauthorised network access. | 3 | 3 | **9/25** |
| R-02 | An attacker who already has OT network access gets access to PLC/HMI systems and tries to manipulate the process. | 3 | 5 | **15/25** |
| R-03 | An attacker compromises the Historian in Waterworks OT and tries to use its allowed connection to reach Pump Station OT. | 4 | 5 | **20/25** |

The scores are provisional. The scenarios also have different starting points, so the likelihood scores should not be compared without considering what the attacker is assumed to have already compromised.

---

## R-01 – Unauthorised access to the OT network

### Scenario

An attacker compromises an employee's IT account and gets access to the IT network. The attacker then tries to move from IT into the OT network and gain unauthorised network access.

For this risk, I stop the scenario at access to the OT network. I do not assume that the attacker can also access or control a PLC or HMI. I assess that separately in R-02.

### Likelihood: 3/5

I have assessed the likelihood as 3.

An employee account could be compromised, for example through phishing. An attacker with access to the IT network could then look for connections or routes towards OT.

In my Packet Tracer model, I configured ACL rules intended to block traffic from the IT subnet to the Waterworks OT and Pump Station OT subnets. This makes direct access more difficult in the tested setup. However, the simulation does not prove that every possible route or access method is blocked.

### Consequence: 3/5

I have assessed the consequence as 3.

Unauthorised access to OT could give an attacker information about the network and create an opportunity to investigate further. But access to the network does not automatically mean that the attacker can reach or change PLCs, HMIs or the physical process.

I therefore do not consider network access alone to be a critical consequence. The possible impact becomes more serious if the attacker can get further access to important systems. That is the focus of R-02.

### Risk score

**3 × 3 = 9/25**

---

## R-02 – Unauthorised manipulation of PLC and HMI systems

### Scenario

For this scenario, I assume that the attacker already has access to the OT network. The attacker then tries to get access to PLC or HMI systems and change PLC programs, process values, setpoints or information shown on the HMI.

The initial move from IT into OT is not part of this risk. Here, I focus on whether the attacker can get from the OT network to the actual systems and components.

### Likelihood: 3/5

I have assessed the likelihood as 3.

Being inside the OT network does not automatically give an attacker permission or technical access to every PLC and HMI. It depends on how the systems are protected. Some of the things I would need to investigate further are:

- User accounts and access rights.
- Network restrictions between OT components.
- Protection of engineering workstations.
- Supplier and remote access.
- Whether changes to PLCs and HMIs are monitored and reviewed.

I have not verified all these controls in the fictional environment. The score is therefore a provisional assessment rather than a confirmed likelihood.

### Consequence: 5/5

I have assessed the consequence as 5 if the attacker can change PLC logic or process values in a way that affects critical operations.

A PLC can control equipment such as pumps and valves. If its logic or settings are changed without permission, this could affect how the process runs. Changes to an HMI could also give operators incorrect information and make it harder for them to understand what is happening.

Depending on what is changed, the impact could involve pumping, water treatment, water supply, water quality or employee safety. I have used level 5 because successful manipulation of critical process functions could have serious consequences for a water supply. This does not mean that every PLC or HMI compromise would automatically have that impact.

### Risk score

**3 × 5 = 15/25**

---

## R-03 – Movement from Waterworks OT to Pump Station OT

### Scenario

For this scenario, I assume that an attacker has already compromised the Historian in the Waterworks OT network. The attacker then tries to use the communication that is allowed from the Historian to reach systems in the Pump Station OT network.

The initial compromise of the Historian is not what I am scoring here. I am looking at what the attacker may be able to reach after compromising it.

### What I found in the network configuration

The relevant network details in my Packet Tracer model are:

| Network area / asset | IP address |
|---|---|
| Waterworks OT | 192.168.30.0/24 |
| Pump Station OT | 192.168.40.0/24 |
| Historian | 192.168.30.30 |

On router `R-OT-PS-01`, the ACL allows the Historian at `192.168.30.30` to communicate with the whole Pump Station OT subnet (`192.168.40.0/24`). The next rule blocks other traffic from the Waterworks OT subnet to the Pump Station OT subnet.

This means that the ACL does restrict communication between the two OT networks, but it also allows the Historian to reach the whole Pump Station OT subnet.

That does not prove that the Historian can take control of a PLC or HMI. Other controls, such as authentication, application permissions and restrictions on the destination systems, may still prevent that.

### Likelihood: 4/5

I have assessed the likelihood as 4, based on the assumption that the Historian has already been compromised.

The reason is that the ACL allows the Historian to communicate with the entire Pump Station OT subnet. An attacker using the compromised Historian would therefore have an allowed network path towards that area.

I do not mean that the attacker would automatically compromise the Pump Station systems. The score reflects the network path I found in the simulation. I would need to investigate the destination systems and the services they allow before making a stronger conclusion.

### Consequence: 5/5

I have assessed the consequence as 5 if the attacker can use this path to get further access and affect important PLC or HMI systems in the Pump Station OT network.

If the attacker could manipulate pump control or other critical functions, this could affect pumping and the wider water supply. Possible consequences could involve water supply, water quality and employee safety.

The score assumes that the attacker manages to influence critical functions. A permitted network connection by itself does not prove that this will happen.

### Risk score

**4 × 5 = 20/25**

---

## What the three risks show

When I reviewed the scenarios, I found it useful to separate three different parts of an attack:

1. **R-01 – Getting into OT:** Can an attacker move from the IT network into the OT network?
2. **R-02 – Reaching important components:** If the attacker is already in OT, can they access and manipulate PLC or HMI systems?
3. **R-03 – Moving between OT areas:** If the Historian is compromised, can the attacker use its allowed communication path to reach Pump Station OT?

The risks can be part of the same wider attack, but they describe different events. The starting point is not the same in all three scenarios. R-03 assumes that the Historian is already compromised, while R-01 starts with an attacker who has compromised an IT account. This is important when comparing the likelihood scores.

R-03 has the highest score in this assessment (20/25). I gave it this score because the current ACL allows the Historian to communicate with the whole Pump Station OT subnet. I see this as a reason to review the rule and check whether the access can be made more specific. It is not proof that the Pump Station OT systems can be compromised.

## Improvements I would look at

Based on the work, these are some improvements I would investigate further:

- Review the ACL rules between IT, DMZ and OT.
- Limit access to PLCs, HMIs and engineering systems based on user roles and actual tasks.
- Restrict the Historian's communication to only the systems, protocols and services it needs.
- Consider whether the Historian should be placed in a separate network zone, with carefully controlled connections to the OT systems it needs to communicate with.
- Monitor network traffic and changes to important OT systems.
- Review remote and supplier access.
- Keep backups and version history of PLC programs and configurations.

These are recommendations for further work. I have not implemented or tested all of them in the Packet Tracer model.

## Limitations

There are some clear limitations to this assessment:

- Solby Vandforsyning is a fictional case.
- The network is a simplified Cisco Packet Tracer simulation, not a complete industrial control system.
- The scores are my provisional assessments based on the scenarios and information available.
- I have not verified all endpoint, application, identity or operational security controls.
- An allowed network connection does not automatically mean that the destination system can be controlled.
- This is not a complete threat analysis or a validated risk assessment for a real water utility.
- This 5 × 5 assessment is supplementary and separate from the original DREAD assessment.

## What I learned

Working with the two risk assessment methods helped me understand why it is important to describe exactly what has happened in a risk scenario.

I also learned to separate network access from access to the actual OT components. An attacker may be able to reach a network without being able to change the process. The possible consequences become much more serious if the attacker can manipulate PLCs or other systems that affect the physical operation.

---

*Method: Likelihood × Consequence (5 × 5), based on the method discussed in my IT Security Governance course. This is a supplementary assessment and does not replace the original DREAD assessment.*
