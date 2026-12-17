# Task 5 – Simulating an OT/ICS Cyberattack

## Overview

This practical exercise was completed in the TryHackMe room **Notable OT/ICS Cyberattacks**. It recreates a simplified version of the FrostyGoop incident using a simulated apartment heating controller.

The objective was to identify the controller, understand what its inputs and outputs represented, and observe how unauthorised commands could affect the simulated heating system.

All activity described here took place inside the authorised TryHackMe lab. The controller and heating system were simulations, not real equipment.

## 1. Discovering the target

The exercise used two machines:

- **Target:** the simulated heating controller.
- **AttackBox:** the machine used to perform the assessment.

The first Nmap scan checked the 1,000 most common TCP ports. It showed Telnet on port 23. A scan of all TCP ports revealed three open ports:

| Port | Service | Observation |
|---|---|---|
| 23/TCP | Telnet | Remote management console |
| 502/TCP | Modbus | Industrial communication service |
| 54545/TCP | Unknown | Later identified as the web-based HMI |

This showed why relying only on a default port scan can give an incomplete picture of an OT device. The Modbus service was not found by the default scan.

![Nmap scan showing the discovered TCP services](./images/fe7c85d9-d6aa-4e68-9016-9e47d17d761e.webp)

*Figure 1: Nmap scan of all TCP ports identifying Telnet (23), Modbus TCP (502) and the service later identified as the HMI (54545).*

## 2. Exploring the Telnet console

I connected to the Telnet service on port 23. The console identified itself as an **ENCO control Telnet Server v1.00**.

The console did not ask for a username or password. It exposed commands for viewing temperature sensors and the state of inputs and outputs. The room also warned not to run commands that change the device state during this inspection step.

The `owire` command displayed three temperature sensors. The `io` command could be used to inspect the controller's input and output states.

This demonstrated that information about an OT process could be available through a remote management interface without an authentication prompt in this simulated environment. Telnet also sends information in plain text.

![ENCO Telnet console and its available commands](./images/bd0fbe46-77d8-4264-bf26-dd7c3b7107bf.webp)

*Figure 2: The simulated ENCO Telnet console opens without prompting for a username or password and displays commands for inspecting the controller.*

## 3. Identifying the controller with AtomICS

The exercise used **AtomICS**, an OT/ICS assessment toolkit installed on the AttackBox.

AtomICS was launched in active mode using the `--active` option. The room explains that its default safe mode is read-only, while active mode enables write and other state-changing actions.

I selected the Modbus protocol module and connected to the target on TCP port 502. The device identity response showed:

| Field | Value |
|---|---|
| Vendor name | ENCO |
| Product code | ENCO-CTRL |
| Major/minor revision | 1.00 |

The device identity information helped confirm what type of simulated controller was being examined.

![AtomICS device identity information for the ENCO controller](./images/4727ff82-68e5-4e4e-aed6-a54d2f0ce5c0.webp)

*Figure 3: AtomICS reads the device identity and reports vendor ENCO, product code ENCO-CTRL and firmware revision 1.00.*

**Safety note:** Active mode can change device states. AtomICS must only be used in an authorised lab or on systems where explicit permission has been granted. It must not be used against real OT/ICS equipment without appropriate authorisation and safeguards.

## 4. Reading Modbus data and understanding the HMI

The exercise introduced two Modbus data types:

- **Coils:** single-bit values, where 1 represents on and 0 represents off.
- **Registers:** 16-bit values that can represent measurements such as temperature or pressure.

I read coils starting at address 0 and registers starting at address 0. The HMI was available in a browser on TCP port 54545. By comparing the Modbus values with the HMI display, the exercise showed what the values represented.

### Modbus-to-HMI mapping

| Modbus address | HMI meaning |
|---|---|
| Register[0] to Register[2] | Temperatures for floors 1–3 |
| Register[8] | Boiler pressure |
| Register[9] | Flow rate |
| Register[10] | Outside temperature |
| Coil[0] to Coil[4] | Output channels 1–5 |

The registers stored whole numbers rather than decimal values. For example, a temperature of 19.52 °C was represented as 1952. The outside temperature was represented as 50536, which the room explained as an encoded negative value corresponding to -15.000 °C.

The HMI identified the output channels as:

| Coil | Output |
|---|---|
| Coil[0] | Boiler ignition |
| Coil[1] | Circulation pump |
| Coil[2] | Zone 1 valve |
| Coil[3] | Zone 2 valve |
| Coil[4] | Zone 3 valve |

Understanding this mapping was important because it connected the raw Modbus values to the physical process represented by the simulation.

![Modbus register values compared with the heating system HMI](./images/6c754db0-1e72-41d3-be1a-4b10d786be02.webp)

*Figure 4: Modbus register and coil values mapped to the corresponding temperatures, pressure, flow rate, outside temperature and output channels.*

## 5. Changing the heating controller state

The exercise then demonstrated how a Modbus write could change an output.

A single write changed **Coil[0]**, the boiler ignition output, to 0 (off). The HMI initially showed that the boiler was still on afterwards. The explanation in the room was that the controller's own program detected the demand for heat and switched the boiler back on.

To demonstrate how repeated commands could override that behaviour, the exercise used AtomICS' **Hold Write** function. It repeatedly wrote 0 to Coil[0] at an interval of 0.1 seconds.

The lab output recorded:

- 1,615 write operations.
- 0 errors.
- 163 seconds elapsed.

During the simulation, the boiler output switched off while the circulation pump and zone valves remained on. The system therefore continued circulating water, but without the boiler heating it. The displayed temperatures fell; the room reports that Floor 1 dropped from approximately 19.9 °C to 12.4 °C in under three minutes.

When the repeated writes were stopped with Ctrl+C, the controller regained control of the output, switched the boiler on again and the building began to warm up.

![Simulated heating system after the repeated Modbus writes](./images/f716d9ab-0c31-483d-b280-f1ee3e6ded44.webp)

*Figure 5: The HMI shows the boiler ignition output switched off while the simulated floor temperatures have fallen.*

This demonstrated how repeated unauthorised commands can interfere with the normal operation of an industrial process, even without exploiting a software vulnerability or installing malware.

## 6. Answers to the task questions

| Question | Answer |
|---|---|
| Which register is associated with boiler pressure? | Register 8 |
| Which coil would be set to 0 to disable heating on the second floor? | Coil 3 |
| Which I/O channel is associated with outside temperature? | Channel 8 |

## 7. Security observations and lessons learned

The practical exercise highlighted several OT security concerns:

1. **Unauthenticated access:** The simulated Telnet console and HMI did not request credentials during the exercise.
2. **Legacy management protocol:** Telnet sends data in plain text, which creates confidentiality risks.
3. **Industrial protocol exposure:** The Modbus TCP service was reachable on port 502 and accepted read and write operations in the lab.
4. **Process impact:** Changing a single output affected the heating process represented by the simulation.
5. **Control logic is not a security boundary:** The controller's own logic switched the boiler back on after a single write, but repeated writes were able to keep the output off during the exercise.
6. **Asset discovery matters:** Scanning all TCP ports revealed services that were not visible in the default Nmap scan.

From a defensive perspective, this exercise supports the importance of restricting access to OT networks and controller services, using secure and controlled remote access, monitoring unusual commands and write activity, and applying appropriate safeguards to critical control functions. These are general lessons from the lab, not controls that I implemented or tested in this exercise.

## Scope and limitations

- The target was a simulated ENCO heating controller in TryHackMe.
- The observed temperatures and process behaviour came from the lab simulation.
- The exercise demonstrates a possible attack path in this environment; it does not prove that every real controller behaves in the same way.
- No real heating system or industrial equipment was accessed.
- The exercise focused on discovery, reading controller data and changing a simulated output. It was not a full security assessment of an operational OT environment.
