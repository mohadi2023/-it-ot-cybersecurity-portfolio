# TRITON / TRISIS – OT/ICS Case Study

## Overview

TRITON (also known as TRISIS or HatMan) is an attack framework designed to interact with industrial Safety Instrumented System (SIS) controllers. It became publicly known after an incident at a petrochemical facility in the Middle East in 2017.

Unlike attacks that focus mainly on ordinary process control, TRITON specifically targeted safety controllers. This made the incident especially significant because an SIS is intended to help prevent hazardous conditions and bring an industrial process to a safe state.

This case study is based on public incident reporting and threat intelligence. It is part of my learning about OT/ICS security and is not based on testing a real industrial environment.

## What is an SIS?

A Safety Instrumented System (SIS) is designed to monitor defined safety-critical conditions and carry out predetermined safety actions when required.

For example, if a process reaches a dangerous pressure or temperature, an SIS may initiate a shutdown or another protective action. The exact response depends on the safety design of the facility.

An SIS is different from the basic process control system:

- **Basic process control system (BPCS / PLC):** Controls the normal operation of the industrial process.
- **HMI:** Displays process information and allows operators to monitor and interact with the process.
- **SIS:** Provides dedicated safety functions intended to reduce the risk of hazardous events.

The SIS is an important protection layer. It should not be treated as a replacement for safe process design, mechanical protection or operational procedures.

## What happened in the TRITON incident?

Public reporting describes an attacker gaining access to an SIS engineering workstation and using TRITON to interact with Schneider Electric Triconex safety controllers.

The framework was capable of manipulating the controller's memory and safety-related functionality. The incident resulted in some controllers entering a fail-safe state, which caused an automatic shutdown of the industrial process.

The shutdown helped reveal that something was wrong and led to an investigation. Public reporting indicates that the attackers' activity had the potential to interfere with the SIS's ability to perform its intended safety function.

It is important to distinguish between the observed incident and the potential consequences: the reported shutdown was an operational disruption, while the larger concern was that a compromised safety system could fail to provide its intended protection during a hazardous process condition.

## Why was this significant?

TRITON demonstrated that attackers may target not only the systems that control an industrial process, but also the systems designed to protect people, equipment and the environment.

If an ordinary process controller is compromised, an attacker may be able to manipulate the process. A functioning and independent SIS may still be able to detect certain dangerous conditions and initiate a protective action.

If the SIS itself is compromised, that protection may be weakened, altered or unavailable. This can increase the potential consequences of another failure or malicious change in the process control environment.

This does not mean that every other protection disappears. Facilities may also rely on mechanical safeguards, independent protection layers, alarms and operating procedures. However, compromising the SIS can undermine a critical safety layer.

## OT security lessons

The incident highlights several important security considerations:

- **Protect SIS engineering workstations:** Access to systems used to engineer or maintain safety controllers should be tightly controlled.
- **Restrict access to safety networks:** Communication paths into safety-related environments should be limited to what is necessary and explicitly authorised.
- **Control privileged access:** Administrative and engineering privileges should be assigned carefully, monitored and reviewed.
- **Manage changes:** Changes to safety logic, controller configuration and engineering software should follow an approved process and be independently verified.
- **Monitor engineering activity:** Unexpected controller programming activity, configuration changes or unusual access to safety systems should be investigated.
- **Maintain recovery capability:** Approved backups, documented recovery procedures and tested incident response arrangements are important.
- **Preserve safety independence:** The design should consider how safety functions remain dependable if ordinary process control or connected IT systems are compromised.

## Detection and response considerations

A defensive approach can include:

- Maintaining an inventory of SIS controllers, engineering workstations and authorised connections.
- Recording approved changes to safety logic and configurations.
- Reviewing logs and available monitoring data for unexpected engineering access or programming activity.
- Using passive network monitoring where appropriate to understand communications without disrupting operational equipment.
- Coordinating investigations with process engineers and safety personnel.
- Following established incident procedures before making changes to safety-related systems.

Monitoring alone cannot guarantee detection. A security investigation must also consider process behaviour, engineering records, controller diagnostics and the operational context.

Any testing or response activity in a production OT environment must be authorised and planned with the people responsible for process safety and operations.

## Comparison with Stuxnet

| Area | Stuxnet | TRITON / TRISIS |
|---|---|---|
| Main target | Industrial control systems and PLC logic | Safety Instrumented System controllers |
| Main concern | Manipulation of the industrial process and concealment of effects | Interference with safety functions intended to protect the process |
| Security lesson | Verify control logic and process data | Protect the systems responsible for safety functions |

Both incidents show that cyber activity in OT can have consequences beyond IT systems and may affect physical operations.

## My key takeaways

The main lesson I take from TRITON is that OT security and functional safety are closely connected.

Protecting the normal process control system is not enough on its own. Safety-related systems also need strong access control, network protection, change management, monitoring and recovery planning.

The incident also helped me understand why SIS security must be considered separately from ordinary PLC and HMI security. A compromised safety system can undermine a protection layer that is intended to reduce the consequences of dangerous process conditions.

## Scope and learning status

This is a study-based case analysis using public sources. I have not tested TRITON, interacted with safety controllers or assessed a real industrial environment.

## Sources

- Mandiant / Google Cloud, [Attackers Deploy New ICS Attack Framework "TRITON" and Cause Operational Disruption to Critical Infrastructure (14 December 2017)](https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton).
- MITRE ATT&CK, [Triton – Software S1009](https://attack.mitre.org/software/S1009/).
- MITRE ATT&CK, [Triton Safety Instrumented System Attack – Campaign C0030](https://attack.mitre.org/campaigns/C0030/).
- CISA, FBI and DOE, [Tactics, Techniques, and Procedures of Indicted State-Sponsored Russian Cyber Actors Targeting the Energy Sector (AA22-083A)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-083a).
