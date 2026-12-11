# OT Asset Inventory – Solby Vandforsyning

## Project context

This asset inventory was created as part of my IT/OT cybersecurity elective project. It is based on the fictional water supply company **Solby Vandforsyning** and the network model built in Cisco Packet Tracer.

The inventory contains 14 assets from the IT network, DMZ, Waterworks OT network and Pump Station OT network.

> **Note:** Solby Vandforsyning is a fictional case. The devices and IP addresses are part of a study simulation and do not describe a real water supply.

## Purpose

The purpose of the asset inventory is to get an overview of the devices in the simulated environment, what they are used for, who is responsible for them, and which network zone they belong to.

This is an important starting point for understanding the OT environment and identifying possible security risks.

## Asset overview

| Asset ID | Area | Asset name | Function | Type | IP address | Zone |
|---|---|---|---|---|---|---|
| AS-01 | IT | IT-PC | User workstation | PC | 192.168.10.10 | L4 – IT |
| AS-02 | IT | IT-switch | Connects IT devices | Switch | Not specified | L4 – IT |
| AS-03 | IT/DMZ | R-IT-DMZ-01 | Routing and ACL segmentation | Router | 192.168.10.1 / 192.168.20.1 / 192.168.30.1 | L4 / DMZ / L3 |
| AS-04 | DMZ | DMZ-switch | Connects DMZ devices | Switch | Not specified | L3.5 – DMZ |
| AS-05 | DMZ | DMZ-server | Server function in the DMZ | Server | Not specified | L3.5 – DMZ |
| AS-06 | Waterworks OT | OT-sensor | Measures process data | Sensor / IoT | Not specified | L0 – Process |
| AS-07 | Waterworks OT | PLC | Controls process functions | PLC | 192.168.30.10 | L1 – Control |
| AS-08 | Waterworks OT | HMI | Allows operators to monitor and operate the process | HMI | 192.168.30.20 | L2 – Supervisory |
| AS-09 | Waterworks OT | Historian | Collects and stores process data | Historian / server | 192.168.30.30 | L3 – Operations |
| AS-10 | Waterworks OT | Actuator / mock device | Represents an effect on the process | Actuator | Not specified | L0 – Process |
| AS-11 | Pump Station OT | PLC – Pump Station | Controls the pump station process | PLC | 192.168.40.10 | L1 – Control |
| AS-12 | Pump Station OT | HMI – Pump Station | Monitoring and operation | HMI | 192.168.40.20 | L2 – Supervisory |
| AS-13 | Pump Station OT | OT-switch | Connects devices at the pump station | Switch | Not specified | L1/L2 – OT |
| AS-14 | Pump Station OT | R-OT-PS-01 | Routing and ACL between OT networks | Router | 192.168.30.254 / 192.168.40.1 | L3 / L1 – OT |

## Asset ownership and support

The original asset list assigns responsibility to the following roles:

- **IT:** IT workstation, IT switch and DMZ server.
- **Network responsible:** Network routers and switches.
- **OT responsible:** Sensors, PLCs, HMIs, Historian and actuator.

Supplier support was marked as **not verified** for all listed assets. Manufacturer, model, operating system or firmware details were mostly not specified in the project inventory.

The fields for purchase date, registration date, update date, installation date and latest maintenance were left blank in the original spreadsheet. They are therefore not presented as known information here.

## Important OT assets

Some assets are especially important because they are directly related to monitoring or controlling the water supply process:

- **PLC:** Controls process functions.
- **HMI:** Gives operators a way to monitor and operate the process.
- **Historian:** Collects and stores process data.
- **OT sensor:** Provides measurements from the process.
- **Actuator:** Represents a device that can affect the process.
- **Pump station PLC and HMI:** Support control and monitoring at the pump station.

The routers and switches are also important because they connect the different network areas and enforce the intended network separation.

## Connection to the risk assessment

The asset inventory supports the separate OT cyber risk assessment. It helps identify which devices and network components may be affected by threats such as:

- Unauthorised access from IT to OT.
- Unauthorised changes to PLC or HMI systems.
- Uncontrolled communication between OT network segments.

The risk assessment is based on the fictional Packet Tracer case. Its scores are indicative assessments, not measured values or a validated risk analysis.

## Limitations

This inventory describes the assets included in the study project. It is not a complete asset inventory for a real water supply.

Some technical details were not available in the original spreadsheet, including several IP addresses, manufacturers, models and firmware versions. Supplier support was also not verified.

In a real OT environment, these details should be checked and maintained as part of the asset management process.

## What I learned

Working with the asset inventory helped me understand why it is important to know what is connected to an OT network before carrying out a risk assessment.

I also learned that an asset inventory should include more than device names. It should describe each asset's function, location, network zone, ownership and technical information where available.

---

*Source: Bilag D – Asset Management, Solby Vandforsyning (fictional study case).*
