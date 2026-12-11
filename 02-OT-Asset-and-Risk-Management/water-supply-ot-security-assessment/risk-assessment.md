# OT Cyber Risk Assessment – Solby Vandforsyning

## Project context

This risk assessment was created as part of my IT/OT cybersecurity elective project. It is based on the fictional water supply company **Solby Vandforsyning** and the network model built in Cisco Packet Tracer.

The assessment identifies three possible manipulation-related risks in the simulated environment. The scores are based on the assessment template used in the project.

> **Important:** Solby Vandforsyning is a fictional case. The scores are indicative assessments for a study project. They are not measured values or a validated risk assessment for a real water supply.

## Assessment method

The assessment uses the **DREAD risk assessment model**. DREAD is a way to rate and compare security threats using five criteria. Each criterion is given a score from 1 to 10, where a higher score means a higher level of concern.

| Letter | Criterion | Meaning |
|---|---|---|
| D | Damage | How much damage could the threat cause? |
| R | Reproducibility | How easily can the attack be repeated? |
| E | Exploitability | How easy is it to carry out the attack? |
| A | Affected users | How many users or people could be affected? |
| D | Discoverability | How easy is it to find the vulnerability or weakness? |

The overall score is calculated as the average of the five values:

**DREAD score = (Damage + Reproducibility + Exploitability + Affected users + Discoverability) / 5**

The result is a score between 1 and 10. A higher score indicates a more serious threat in this assessment.

## Risk overview

| Risk ID | Threat event | Physical asset | Logical asset | From (zone / connection) | Risk score |
|---|---|---|---|---|---:|
| R-01 | Unauthorised access from IT to OT networks | R-IT-DMZ-01 / Network infrastructure | ACL configuration / network access | L4 – IT network | 7.2 |
| R-02 | Unauthorised change or misuse of PLC/HMI | PLC / HMI | PLC control logic / HMI access | L1 – IACS control / L2 – Local monitoring | 7.4 |
| R-03 | Unauthorised communication between OT network segments | R-OT-PS-01 / Network infrastructure | Routing / ACL configuration | L3 – Operations network / L1 – IACS control | 7.0 |

## Risk 01 – Unauthorised access from IT to OT networks

**Threat sources:** External actors, such as hackers, nation-states and criminal organisations.

**Description:** An attacker who gains access to the company's IT network may try to reach OT systems through the network infrastructure. If access is achieved, systems used to monitor or control the water supply could be affected.

The Packet Tracer tests showed that some traffic was blocked, but the results were not the same for all tested destinations.

| Scoring field | Damage | Reproducibility | Exploitability | Affected users | Discoverability |
|---|---:|---:|---:|---:|---:|
| Score | 8 | 7 | 6 | 8 | 7 |

**Average risk score: 7.2**

## Risk 02 – Unauthorised change or misuse of PLC/HMI

**Threat sources:** External actors, such as hackers, nation-states and criminal organisations, and internal actors, such as employees and contractors.

**Description:** If an attacker gains access to a PLC or HMI, configurations or control functions could potentially be changed. Operators could also lose a reliable overview of the process.

This risk was identified from the system design. The simulation did not demonstrate a compromise of a PLC or HMI.

| Scoring field | Damage | Reproducibility | Exploitability | Affected users | Discoverability |
|---|---:|---:|---:|---:|---:|
| Score | 9 | 6 | 7 | 8 | 7 |

**Average risk score: 7.4**

## Risk 03 – Unauthorised communication between OT network segments

**Threat sources:** External hackers and internal actors, such as employees, contractors and system administrators.

**Description:** If communication rules between OT network segments are not sufficiently restricted, a compromised system may be able to reach other systems.

ACL rules were implemented in the Packet Tracer model. However, the test results show that the rules should be reviewed and further restricted before they can be considered fully verified.

| Scoring field | Damage | Reproducibility | Exploitability | Affected users | Discoverability |
|---|---:|---:|---:|---:|---:|
| Score | 8 | 7 | 6 | 7 | 7 |

**Average risk score: 7.0**

## Main observations

- The PLC/HMI risk received the highest average score in this assessment (7.4).
- Unauthorised access from IT to OT received an average score of 7.2.
- Unauthorised communication between OT network segments received an average score of 7.0.
- The Packet Tracer tests provide some evidence about network access, but they do not prove that the complete simulated environment is secure.
- The assessment identifies possible consequences. It does not show that any of the described attacks actually happened.

## Possible security measures

The project points to several areas that could be considered for reducing the identified risks:

- Review and restrict ACL rules between IT, DMZ and OT network areas.
- Allow only required communication between OT network segments.
- Limit and control access to PLC and HMI systems.
- Review user and administrator access rights.
- Monitor network traffic and access to important OT assets.
- Test and document network rules after changes.

These are possible measures identified from the project findings. They were not all implemented or tested as part of the simulation.

## Limitations

This assessment is based on a fictional study case and a simplified Packet Tracer network. The risk scores are indicative and depend on the assumptions made in the exercise.

The original spreadsheet labels the five scoring fields as D, R, E, A and D, but does not define them. Their meanings should therefore not be assumed from this document alone.

The assessment does not include a validated risk acceptance process, a complete threat analysis or testing in a real industrial environment.

## What I learned

This exercise helped me understand how an asset inventory can be used as a starting point for identifying cybersecurity risks in an OT environment.

I also learned that risk assessments should be connected to the actual system design and test results. It is important to separate risks that were demonstrated in a lab from risks that were identified through analysis.

---

*Source: Bilag C – OT Cyber Risk Assessment, Solby Vandforsyning (fictional study case).*
