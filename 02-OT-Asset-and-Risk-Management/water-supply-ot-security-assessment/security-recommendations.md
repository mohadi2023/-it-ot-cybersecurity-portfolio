# OT Security Recommendations – Solby Vandforsyning

## Purpose

This document presents security recommendations based on the three risks identified in the fictional Solby Vandforsyning study case. The risk scores shown below distinguish between the original DREAD assessment from the elective project and the later supplementary Likelihood × Consequence assessment.

The recommendations are proposals for improving the simulated environment. They were not all implemented or tested in Cisco Packet Tracer.

The purpose is to connect the risk assessment with practical security measures that could help protect the availability, integrity and safe operation of an OT environment.

## Summary of recommendations

| Priority | Recommendation | Main risk addressed |
|---|---|---|
| High | Restrict and verify communication between IT, DMZ and OT | R-01 |
| High | Apply least-privilege access to PLC and HMI systems | R-02 |
| High | Restrict communication between Waterworks OT and Pump Station OT | R-03 |
| Medium | Review whether the Historian should be placed in a separate, controlled zone | R-03 |
| Medium | Monitor important OT network traffic and access | R-01, R-02, R-03 |
| Medium | Manage changes and maintain tested backups of OT configurations | R-02 |
| Medium | Review access rights and supplier access regularly | R-01, R-02 |

The priorities are indicative recommendations for this study case. They are not the result of a formal risk treatment decision by a real organisation.

## R-01 – Unauthorised access from IT to OT networks

**Original DREAD score: 7.2**  
**Supplementary Likelihood × Consequence score: 9/25**

### Recommendation 1: Restrict communication between IT, DMZ and OT

Network communication should be limited to the specific connections required for operations.

Possible actions:

- Review the ACL rules on the routers.
- Define which source systems need to communicate with which destination systems.
- Allow only the required protocols and ports where this level of control is supported.
- Avoid broad rules that allow all other IP traffic.
- Review whether the DMZ provides the required separation between IT and OT.
- Document approved communication paths and the reason for each one.

**Why this matters:** If an IT workstation is compromised, network restrictions can make it harder for an attacker to reach systems used for monitoring or controlling the water supply.

**Connection to the project:** The simulation showed that selected traffic from the IT network to OT addresses was blocked. The ACL also contains a `permit ip any any` rule after the two deny rules. This means that traffic not matched by those deny rules can still be permitted when it reaches this ACL. The rule is applied inbound on the IT-facing router interface, so it should not be described as allowing all traffic everywhere. However, it is broader than a least-privilege rule set. The organisation should identify the traffic that is actually required and replace the broad permit with specific allow rules where practical, followed by testing.

### Recommendation 2: Control remote and administrative access

Access to OT systems should be limited to authorised people and approved methods.

Possible actions:

- Use individual user accounts instead of shared accounts where possible.
- Apply multi-factor authentication for remote access where supported.
- Use a controlled access point, such as a managed jump host, for approved administrative access.
- Limit supplier access to approved systems and agreed time periods.
- Record and review remote and administrative sessions.

**Why this matters:** Remote access and privileged accounts can provide a route into important OT systems. Controlling these access paths reduces the chance of unauthorised access.

This recommendation is a proposed control. Remote access was not modelled or tested in the Packet Tracer project.

## R-02 – Unauthorised change or misuse of PLC/HMI

**Original DREAD score: 7.4**  
**Supplementary Likelihood × Consequence score: 15/25**

### Recommendation 3: Apply least-privilege access to PLC and HMI systems

Users should only have the access needed to perform their assigned tasks.

Possible actions:

- Separate operator and engineering permissions where the systems support it.
- Restrict who can change PLC logic or device configurations.
- Protect engineering workstations and administrator accounts.
- Avoid shared or default credentials.
- Review access rights when employees or contractors change roles or leave.

**Why this matters:** Unauthorised changes to PLC logic or HMI settings could affect process control or give operators an incorrect view of the process.

The study identified this risk through analysis. The Packet Tracer simulation did not demonstrate a PLC or HMI compromise.

### Recommendation 4: Control changes and maintain backups

Changes to PLC logic, HMI configuration and other important OT settings should follow a documented process.

Possible actions:

- Record what is changed, who approved it and why.
- Keep protected backups of important configurations.
- Test backups and recovery procedures where possible.
- Compare changes with an approved baseline.
- Plan changes carefully to avoid unnecessary impact on operations.

**Why this matters:** A documented change process helps reduce accidental or unauthorised changes. Tested backups can support recovery if a configuration is lost or changed incorrectly.

Backup and change-management procedures were not implemented or tested in this study project.

## R-03 – Unauthorised communication between OT network segments

**Original DREAD score: 7.0**  
**Supplementary Likelihood × Consequence score: 20/25**

### Recommendation 5: Restrict communication between Waterworks OT and Pump Station OT

Communication between the two OT areas should be limited to documented operational requirements.

Possible actions:

- Identify which systems need to communicate across the network boundary.
- Allow only the required source and destination systems.
- Restrict traffic by protocol and port where possible.
- Review the Historian exception and confirm which Pump Station systems actually need to receive its traffic.
- If possible, replace the subnet-wide Historian permit with rules for the specific destination systems and required protocols or ports.
- Review the final `permit ip any any` rule. Define the required traffic first, then consider replacing the broad permit with specific allow rules. Do not remove it without checking which other traffic currently depends on it.
- Test both allowed and blocked communication paths after changes.

**Why this matters:** If one OT system is compromised, limiting communication can reduce the opportunities for the issue to spread to another network area.

**Connection to the project:** The ACL allowed communication from the Historian (192.168.30.30) to the Pump Station OT subnet and blocked other traffic from the Waterworks OT subnet according to the configured rule. The Historian communication was tested successfully. However, the permit rule covers the whole Pump Station OT subnet, rather than one specific destination. The ACL also ends with `permit ip any any`, which permits traffic not matched by the earlier rules when it reaches this inbound interface. The rule set therefore does not implement a default-deny approach. A separate negative test of the general block rule was not completed, so further testing is needed.

### Recommendation 6: Review the Historian's network placement

The organisation should review whether the Historian belongs in the same network segment as the other Waterworks OT systems or whether it would be better placed in a separate, controlled zone.

Possible actions:

- Map which systems send data to the Historian and which systems need to retrieve data from it.
- Identify the exact destinations, protocols and ports required for these data flows.
- Consider a separate Historian or data-collection zone if it provides a useful security boundary.
- Restrict communication into and out of that zone to documented requirements.
- Where technically and operationally appropriate, use read-only access for systems that only need to view process data.
- Check that the design still supports reliable monitoring and operation of the water supply.

**Why this matters:** The current simulation allows the Historian to communicate with the entire Pump Station OT subnet. If the Historian were compromised, this permitted network path could give an attacker an opportunity to attempt further access. A separate zone may help limit that exposure, but placing a system in its own zone does not make it secure by itself. The allowed communication paths and access rights still need to be controlled.

This is a design recommendation for further assessment. A separate Historian zone was not implemented or tested in the Packet Tracer project.

## Recommendations that support all three risks

### OT network monitoring

Monitor relevant traffic between network areas and access to important OT systems.

Possible actions:

- Establish a basic understanding of normal network communication.
- Review unexpected connections between IT, DMZ and OT.
- Record and investigate unusual access to PLCs, HMIs and network devices.
- Retain relevant logs where the equipment supports it.

Monitoring can help identify activity that network restrictions alone may not prevent. Monitoring was not implemented in the Packet Tracer project.

### Regular review and documentation

Network rules, user access and important system configurations should be reviewed regularly and after relevant changes.

Possible actions:

- Keep an up-to-date asset inventory.
- Maintain a communication matrix showing approved connections.
- Document ACL changes and their approvals.
- Repeat relevant tests after configuration changes.
- Record findings, exceptions and unresolved issues.

This supports a better overview of the OT environment and makes it easier to understand whether security controls still match operational needs.

## Suggested order of implementation

For the fictional study case, I would start with the following order:

1. **Review the existing ACL rules.** Identify what traffic is required and assess whether the broad `permit ip any any` statements can be replaced with specific allow rules without disrupting necessary communication.
2. **Narrow the Historian exception.** Confirm the required destinations and services before restricting its access to the Pump Station OT network.
3. **Complete the missing network tests.** Verify both allowed and blocked traffic between the Waterworks OT and Pump Station OT areas.
4. **Review access to PLC and HMI systems.** Identify who should be able to monitor, operate and change configurations.
5. **Document required communication.** Create or maintain a communication matrix for the network areas.
6. **Consider monitoring, backups and change management.** These controls support detection, recovery and safe maintenance.

This order starts with the network controls already included in the project and then moves towards access management and supporting security processes.

## Limitations

These recommendations are based on a fictional study case, a simplified Packet Tracer model and the risks identified in the elective project.

They are not a complete OT security design or a formal implementation plan. Before applying similar measures in a real water supply, the organisation would need to understand its actual processes, availability requirements, equipment capabilities, safety considerations and operational dependencies.

Security changes in an OT environment should be planned and tested carefully. A rule that blocks unwanted traffic must not also interrupt communication required for safe and reliable operations.

## What I learned

This part of the project helped me connect technical network controls with the risks they are intended to reduce.

I learned that configuring an ACL is not enough on its own. The rules must be based on actual communication requirements, tested in both directions where relevant and documented.

I also learned that OT security requires more than network segmentation. Access management, monitoring, backups and controlled changes are important parts of protecting systems used in critical processes.
