pfSense Firewall and Suricata Security Lab

Project Status

In Progress

Project Overview

This project documents a practical network security lab using pfSense as a firewall and Suricata for intrusion detection and prevention.

The goal is to explore how firewalls and intrusion detection systems can be used to monitor, protect and secure network environments.

Objectives

- Configure pfSense firewall rules.
- Understand network segmentation and traffic control.
- Install and configure Suricata.
- Monitor network traffic and security alerts.
- Investigate suspicious network activity.
- Test firewall and intrusion detection capabilities in a controlled lab.

Lab Environment

- Virtualization: EVE-NG
- Firewall: pfSense
- Intrusion Detection/Prevention: Suricata
- Testing machine: Kali Linux
- Additional systems: To be documented.

Project Documentation

The following sections will be completed as the lab progresses:

1. Network topology and architecture.
2. Installation and configuration.
3. Firewall rule implementation.
4. Suricata configuration.
5. Security testing and validation.
6. Screenshots and observations.
7. Lessons learned and recommendations.

Evidence and Results

Screenshots, configurations, test results and observations will be added as each stage is completed.

Disclaimer

All testing is conducted in a controlled lab environment for educational and defensive security purposes.


1. Lab Implementation

1.1 Network Environment

The lab was deployed using EVE-NG to simulate a small enterprise network protected by a pfSense firewall.

Component| Configuration
Virtualization| EVE-NG
Firewall| pfSense
Firewall WAN| 10.10.10.76
Firewall LAN| 192.168.100.254
Kali Linux| 10.10.10.100
Windows 11| 192.168.100.20
IDS Engine| Suricata
Detection Rules| Emerging Threats (ET) Open

1.2 Network Interfaces

pfSense was configured with two network interfaces:

- WAN: em0
- LAN: em1

The WAN interface connects to the external testing network, while the LAN interface provides connectivity to the protected internal workstation.

1.3 Firewall and Intrusion Detection Configuration

The following configurations were completed:

- Verified WAN and LAN interface assignments.
- Confirmed connectivity to the pfSense WAN interface.
- Confirmed Windows 11 connectivity to the pfSense LAN gateway.
- Verified communication between Kali Linux and Windows 11 through pfSense.
- Confirmed Suricata installation.
- Configured Suricata on the LAN interface.
- Selected IDS mode.
- Enabled Emerging Threats (ET) Open rules.
- Successfully updated detection rules.
- Started the Suricata LAN monitoring service.

1.4 Connectivity Validation

Connectivity tests were performed to verify communication between network components.

Test| Result
Kali to pfSense WAN| Successful
Windows 11 to pfSense LAN| Successful
Kali to Windows 11 through pfSense| Successful

1.5 Initial Security Monitoring

Suricata was started on the LAN interface in IDS mode.

The initial alert page was empty. After generating controlled ICMP traffic from Kali Linux to Windows 11, alerts appeared in the Suricata alert interface.

The exact alert signature, classification, source and destination details, and severity will be documented after reviewing the captured alert evidence.

2. Evidence and Screenshots

The following evidence will be added:

1. EVE-NG lab topology.
2. pfSense WAN and LAN interface configuration.
3. Kali and Windows connectivity tests.
4. Suricata interface configuration.
5. Emerging Threats rule update confirmation.
6. Suricata service status.
7. Suricata alert details.

3. Project Status

Implementation: Initial configuration completed.

Validation: Network connectivity and initial alert visibility confirmed.

Pending: Detailed alert analysis, additional detection tests, evidence screenshots and final recommendations.


4. Testing Methodology

Testing was conducted within an isolated EVE-NG lab environment to validate network connectivity, firewall routing, and Suricata intrusion detection.

4.1 Testing Scope

- Test host: Kali Linux ("10.10.10.100")
- Protected workstation: Windows 11 ("192.168.100.20")
- Firewall: pfSense
- Monitoring engine: Suricata IDS

4.2 Tests Performed

Test| Method| Observation
Firewall WAN connectivity| Ping from Kali to pfSense WAN| Successful
LAN gateway connectivity| Ping from Windows 11 to pfSense LAN| Successful
Inter-network connectivity| Ping from Kali to Windows 11| Successful
Traffic path validation| Traceroute from Kali to Windows 11| Traffic routed through pfSense
IDS monitoring| Generated controlled ICMP traffic| Suricata alerts appeared after testing

4.3 Initial Results

The tests confirmed that pfSense was routing traffic between the WAN and LAN networks. Suricata was also able to display alerts during the monitoring exercise.

The exact alert signatures, classifications, source and destination addresses, and severity levels will be documented after reviewing the alert evidence.

4.4 Safety and Scope

All testing was performed within the controlled EVE-NG lab environment. No external systems were targeted.


5. Limitations and Observations

5.1 Observations

- pfSense successfully routed traffic between the WAN and LAN networks.
- Network connectivity between Kali Linux and Windows 11 was confirmed.
- Suricata successfully started in IDS mode on the LAN interface.
- Emerging Threats Open rules were enabled and updated successfully.
- Alerts became visible during the initial traffic-monitoring exercise.

5.2 Limitations

- Detailed analysis of the captured alert signatures is still pending.
- Additional security tests are required to evaluate detection coverage.
- IPS mode has not yet been configured or tested.
- Evidence screenshots and supporting configuration details will be added as the project progresses.

5.3 Lessons Learned

- Network segmentation and firewall routing are important foundations for security monitoring.
- IDS visibility depends on correct interface selection and traffic flow.
- Updating detection rules is an important part of maintaining useful security monitoring.
- Alert analysis requires reviewing the signature, source, destination, classification, and severity rather than relying on alert counts alone.


6. Project Architecture and Traffic Flow

6.1 Architecture Overview

The lab uses pfSense as the central firewall and router between the WAN and LAN networks.

- WAN Network: Connects the Kali Linux testing machine.
- pfSense Firewall: Controls and routes traffic between the two networks.
- LAN Network: Contains the protected Windows 11 workstation.
- Suricata IDS: Monitors traffic on the pfSense LAN interface and generates alerts when configured detection rules match observed traffic.

6.2 Traffic Flow

The primary testing path is:

"Kali Linux → WAN Network → pfSense Firewall → LAN Network → Windows 11"

Return traffic follows the reverse path through pfSense.

6.3 Security Monitoring

Suricata is configured in IDS mode on the LAN interface. It monitors traffic visible to that interface and uses the enabled Emerging Threats Open rules to identify potentially suspicious activity.

6.4 Network Configuration Reference

Component| Interface / Address
pfSense WAN| em0 — 10.10.10.76
pfSense LAN| em1 — 192.168.100.254
Kali Linux| 10.10.10.100
Windows 11| 192.168.100.20


7. Security Recommendations

Based on the initial lab implementation, the following improvements are recommended:

1. Firewall Rule Hardening: Apply least-privilege firewall rules and permit only required network traffic.
2. Network Segmentation: Separate testing systems from protected workstations using appropriate network boundaries.
3. Continuous Monitoring: Regularly review Suricata alerts and investigate suspicious events.
4. Detection Rule Maintenance: Keep Emerging Threats Open rules updated.
5. Alert Analysis: Investigate alert signatures, source and destination addresses, classifications, and severity.
6. Log Retention: Establish a process for retaining and reviewing security logs.
7. IPS Evaluation: Consider testing Suricata IPS mode in a separate controlled exercise after validating IDS performance.
8. Documentation: Maintain records of firewall changes, test results, security findings, and remediation activities.

Future Improvements

- Conduct controlled port-scanning and detection tests.
- Evaluate additional Suricata detection rules.
- Integrate security monitoring with a central logging platform.
- Develop an incident investigation and response workflow.
- Document verified findings and remediation recommendations.
