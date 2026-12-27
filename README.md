# RDP Brute-Force Detection & Automated IP Blocking Using Wazuh

A hands-on Security Operations Center (SOC) home lab demonstrating Windows authentication monitoring, custom Wazuh detection rules, Sysmon network telemetry, and automated IP blocking through Windows Firewall.

## Project Overview

This project demonstrates how Wazuh can detect repeated Windows authentication failures originating from the same source IP address and automatically respond by blocking that IP through Windows Firewall.

A custom Wazuh rule correlates five failed authentication events from the same source IP within 60 seconds. When the detection threshold is reached, Wazuh triggers an Active Response that temporarily blocks the source IP for five minutes.

The project combines Windows Security Event Logs, Sysmon telemetry, Wazuh SIEM capabilities, and automated incident response.

## Lab Architecture

| Component | Configuration |
|---|---|
| SIEM / Monitoring | Wazuh Manager 4.14.5 |
| Monitored Endpoint | Windows 10 |
| Endpoint Agent | Wazuh Windows Agent |
| Network Telemetry | Sysmon |
| Test Environment | Kali Linux |
| Detection Rule | Custom Wazuh Rule 100100 |
| Response Mechanism | Windows Firewall via `netsh` |
| Response Duration | 300 seconds (5 minutes) |

### Network Overview

- **Kali Linux (Test Source):** `192.168.0.113`
- **Windows 10 (Monitored Endpoint):** `192.168.0.108`
- **Wazuh Manager:** Ubuntu running under WSL

*These are private lab network addresses, not public IP addresses.*

## Detection Workflow

1. Windows Security Event Logs record failed authentication attempts.
2. Wazuh's built-in rule `60122` identifies matching failed logon events.
3. Custom rule `100100` correlates five matching failures from the same source IP within 60 seconds.
4. Wazuh generates a Level 12 security alert.
5. The configured Active Response invokes the Windows `netsh` command.
6. Windows Firewall temporarily blocks the detected source IP.
7. The temporary block expires after 300 seconds.

## Custom Detection Rule

**Rule ID:** `100100`

**Severity:** Level 12

**Detection Threshold:** 5 failed authentication events

**Timeframe:** 60 seconds

**MITRE ATT&CK:** T1110 – Brute Force

The custom rule uses the source IP address field to correlate matching failed authentication events.

See the full rule and explanation:

- [Custom Rule XML](detection-rules/custom-rule-100100.xml)
- [Detection Rule Explanation](detection-rules/custom-rule-100100-explanation.md)

## Automated Incident Response

Wazuh Active Response is configured to execute the `netsh` command locally on the monitored Windows endpoint when rule `100100` triggers.

**Response Configuration:**

- Command: `netsh`
- Execution location: Local endpoint
- Triggering rule: `100100`
- Timeout: 300 seconds

See the configuration and explanation:

- [Active Response Configuration Screenshot](configs/Active_Response.png)
- [Active Response Explanation](configs/active-response-config-explanation.md)

## Evidence & Screenshots

The following screenshots document the lab environment, Windows event collection, detection process, and automated response.

### 1. Lab Environment

| Evidence | Screenshot |
|---|---|
| Windows 10 Victim Details | ![Victim Details](screenshots/01-victim-details.png) |
| Kali Linux Attacker Details | ![Attacker Details](screenshots/02-attacker-details.png) |
| Wazuh Agent Network Status | ![Agent Status](screenshots/03-wazuh-agent-network-status.png) |

### 2. Windows Event Monitoring

| Evidence | Screenshot |
|---|---|
| Windows Event 4776 | ![Event 4776](screenshots/05-windows-event-4776.png) |
| Windows Event 4625 – A | ![Event 4625 A](screenshots/06-windows-event-4625-a.png) |
| Windows Event 4625 – B | ![Event 4625 B](screenshots/06-windows-event-4625-b.png) |
| Sysmon RDP Connection – A | ![Sysmon A](screenshots/07-sysmon-rdp-connection-a.png) |
| Sysmon RDP Connection – B | ![Sysmon B](screenshots/07-sysmon-rdp-connection-b.png) |

### 3. Wazuh Detection

| Evidence | Screenshot |
|---|---|
| Wazuh Rule 60122 – A | ![Rule 60122 A](screenshots/08-wazuh-rule-60122-a.png) |
| Wazuh Rule 60122 – B | ![Rule 60122 B](screenshots/08-wazuh-rule-60122-b.png) |
| Wazuh Rule 60204 – A | ![Rule 60204 A](screenshots/09-wazuh-rule-60204-a.png) |
| Wazuh Rule 60204 – B | ![Rule 60204 B](screenshots/09-wazuh-rule-60204-b.png) |
| Custom Rule 100100 Triggered | ![Custom Rule Dashboard](screenshots/10-custom-rule-100100-dashboard.png) |
| Custom Rule Full Alert – A | ![Full Alert A](screenshots/10-custom-rule-100100-full-alert-a.png) |
| Custom Rule Full Alert – B | ![Full Alert B](screenshots/10-custom-rule-100100-full-alert-b.png) |

### 4. Automated IP Blocking

| Evidence | Screenshot |
|---|---|
| Windows Firewall Blocking | ![Firewall Blocking](screenshots/11-windows-firewall-blocking.png) |
| Source IP Blocked | ![Blocked Proof](screenshots/12-attacker-blocked.png) |
| Temporary Block Expired | ![Unblocked Proof](screenshots/13-attacker-unblocked.png) |

## Repository Structure

```text
rdp-brute-force-detection-wazuh/
│
├── README.md
│
├── screenshots/
│   ├── 01-victim-details.png
│   ├── 02-attacker-details.png
│   ├── 03-wazuh-agent-network-status.png
│   └── ...
│
├── configs/
│   ├── Active_Response.png
│   └── active-response-config-explanation.md
│
├── detection-rules/
│   ├── custom-rule-100100.xml
│   └── custom-rule-100100-explanation.md
│
├── alerts/
│   └── Wazuh_Custom_Rule_100100_Event.json
│
└── documentation/
    └── lab-setup-and-testing.md
```

## Key Skills Demonstrated

- SIEM Monitoring with Wazuh
- Windows Security Event Log Analysis
- Sysmon Event Monitoring
- Custom Wazuh Detection Rule Development
- Authentication Failure Correlation
- MITRE ATT&CK Mapping
- Windows Firewall Management
- Automated Incident Response
- Security Event Investigation
- SOC Alert Analysis

## Project Outcome

Successfully demonstrated a defensive monitoring and response workflow in a controlled home lab:

- Collected Windows authentication and Sysmon telemetry.
- Generated a custom Level 12 Wazuh detection alert.
- Triggered Wazuh Active Response using the custom rule.
- Verified the Windows Firewall block for the source IP.
- Verified that the temporary block expired after five minutes.

## Disclaimer

This project was developed for educational and defensive cybersecurity purposes in an isolated home lab. All testing was performed on systems under my control.
