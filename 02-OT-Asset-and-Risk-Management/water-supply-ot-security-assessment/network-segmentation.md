# Network Segmentation and Access Control

## Purpose

The simulated water supply network uses separate network areas to limit direct communication between the IT network and OT systems. Access Control Lists (ACLs) were configured on the routers in Cisco Packet Tracer to control selected traffic between these areas.

The work is part of the fictional **Solby Vandforsyning** study case. It is a Packet Tracer simulation and not a configuration from a real water utility.

## Network areas

The relevant IPv4 networks in the tests were:

| Network area | Subnet / address | Purpose |
|---|---|---|
| IT | 192.168.10.0/24 | IT client network |
| DMZ | 192.168.20.0/24 | Separate network area between IT and OT |
| Waterworks OT | 192.168.30.0/24 | Waterworks OT systems, including the PLC, HMI and Historian |
| Pump Station OT | 192.168.40.0/24 | Pump station OT systems |

The DMZ subnet is included to show the full network layout. The ACL configuration and connectivity tests documented below focus on traffic between the IT and OT networks and between the two OT networks; they do not verify all communication involving the DMZ.

## 1. Blocking direct IT-to-OT traffic

An extended ACL named `BLOCK-IT-TO-OT` was configured on router `R-IT-DMZ-01`.

The ACL contains these rules:

| Sequence | Rule | Meaning |
|---|---|---|
| 10 | `deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255` | Deny IP traffic from the IT subnet to the Waterworks OT subnet |
| 20 | `deny ip 192.168.10.0 0.0.0.255 192.168.40.0 0.0.0.255` | Deny IP traffic from the IT subnet to the Pump Station OT subnet |
| 30 | `permit ip any any` | Permit other IP traffic not matched by the earlier rules |

The ACL was applied inbound on `GigabitEthernet0/0`, which has the address `192.168.10.1/24`.

The screenshot below shows the ACL configuration and its application to the interface.

![IT-to-OT ACL configuration](./images/02_ACL-konfiguration.png)

This means traffic entering the router from the IT network is checked against the ACL. The two deny rules specifically block traffic from the IT subnet to the two listed OT subnets.

## 2. Allowing selected communication between OT networks

A second extended ACL named `WW-TO-PS-OT` was configured on router `R-OT-PS-01`.

The ACL contains these rules:

| Sequence | Rule | Meaning |
|---|---|---|
| 10 | `permit ip host 192.168.30.30 192.168.40.0 0.0.0.255` | Permit IP traffic from the Historian at 192.168.30.30 to the Pump Station OT subnet |
| 20 | `deny ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255` | Deny other IP traffic from the Waterworks OT subnet to the Pump Station OT subnet |
| 30 | `permit ip any any` | Permit other IP traffic not matched by the earlier rules |

The ACL was applied inbound on `GigabitEthernet0/1`, which has the address `192.168.30.254/24`.

The order of the rules is important. The Historian exception is placed before the broader deny rule. This allows the specified Historian host to communicate with the Pump Station OT subnet, while other traffic from the Waterworks OT subnet to that subnet is denied.

The screenshot shows the ACL configuration and its application to the router interface.

![Waterworks-to-Pump-Station ACL configuration](./images/06_ACL_OT-segmentering.png)

## 3. Verification and test results

The configuration was checked using `show access-lists` and `show ip interface`. The interface output confirmed that the ACLs were applied inbound on the intended router interfaces.

The following connectivity tests were performed in Packet Tracer:

| Test | Result | What the result shows |
|---|---|---|
| IT client to PLC (192.168.30.10) | Blocked; 4 packets sent, 0 received | The IT client could not reach the Waterworks PLC |
| IT client to Pump Station HMI (192.168.40.20) | Blocked; 4 packets sent, 0 received | The IT client could not reach the Pump Station HMI |
| Historian (192.168.30.30) to Pump Station PLC (192.168.40.10) | Successful; 4 packets received | The selected Historian-to-Pump-Station communication was allowed |

The ACL counters provided additional evidence:

The following screenshot shows the ACL match counter for the permitted Historian traffic.

![Historian ACL match counter](./images/07_ACL-trafikmatch-verifikation.png)

- `BLOCK-IT-TO-OT`: 4 matches on the deny rule for the Waterworks OT subnet and 8 matches on the deny rule for the Pump Station OT subnet.
- `WW-TO-PS-OT`: 4 matches on the permit rule for Historian host `192.168.30.30`.

The successful ping to `192.168.40.10` and the four matches on the Historian permit rule support that the specific exception was used during the test.

## 4. What the tests demonstrate

The tests demonstrate three things in this simulation:

1. Direct traffic from the IT subnet to the tested Waterworks OT and Pump Station OT destinations was blocked.
2. A specific communication path from the Historian to the Pump Station OT subnet was permitted.
3. ACL counters can be used together with connectivity tests to check whether configured rules are matching traffic.

## 5. Limitations

- These tests were performed in Cisco Packet Tracer, which is a simplified network simulation. They do not prove how a real industrial network or physical process would behave.
- The tests cover only the IP addresses and communication paths listed above. They do not verify every possible source, destination, protocol or service.
- The ACLs include a final `permit ip any any` rule. This permits traffic that does not match the earlier rules, so the configuration should not be described as a default-deny policy.
- The successful test was to Pump Station PLC address `192.168.40.10`. The screenshots do not establish that all Pump Station devices or services are reachable from the Historian.

The screenshots below provide examples of the blocked IT-to-OT tests and the successful Historian-to-Pump-Station test.

![IT client blocked from reaching the PLC](./images/03_ACL-test-blokeret.png)

![IT client blocked from reaching the Pump Station HMI](./images/05_ACL-test-blokeret-HMI.png)

![Historian communication with Pump Station PLC allowed](./images/04_OT-kommunikation-efter-ACL.png)

The IT-to-OT ACL match counters are also shown below.

![IT-to-OT ACL match counters](./images/08_ACL-IT-OT-verifikation.png)
- The screenshots show ACL configuration, interface application, ping results and ACL match counters. They do not provide a complete review of all router configurations or a full security assessment.

## What I learned

This exercise helped me understand how extended ACLs can be used to control traffic between IT and OT network segments. I also learned that rule order matters when a specific exception must be allowed before a broader traffic rule is denied.

I learned that checking the ACL configuration alone is not enough. It is also important to test the intended communication paths and review the match counters to see whether the rules are being used as expected.
