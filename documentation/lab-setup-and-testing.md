# RDP Brute-Force Detection Lab – Setup & Testing Documentation

## 1. Introduction

This document describes the setup, configuration, and validation of a Windows authentication monitoring and automated IP-blocking lab using Wazuh, Sysmon, Windows Event Logs, and Windows Firewall.

The objective was to build a defensive SOC-style monitoring environment capable of identifying repeated authentication failures and automatically responding to suspicious activity.

## 2. Lab Environment

The lab consists of three main systems.

| System | Role | IP Address |
|---|---|---|
| Kali Linux | Test source | 192.168.0.113 |
| Windows 10 | Monitored endpoint | 192.168.0.108 |
| Ubuntu WSL | Wazuh Manager | Host environment |

## 2.1 Lab Architecture Diagram

The following diagram illustrates the lab environment, event collection flow, detection process, and automated response.

```mermaid
flowchart TD
    A["Kali Linux<br/>Test Source<br/>192.168.0.113"]

    B["Windows 10<br/>Monitored Endpoint<br/>192.168.0.108"]

    C["Sysmon<br/>Network Telemetry"]

    D["Windows Security<br/>Event Logs"]

    E["Wazuh Windows Agent"]

    F["Ubuntu WSL<br/>Wazuh Manager 4.14.5"]

    G["Custom Wazuh Rule<br/>100100"]

    H["Wazuh Active Response<br/>netsh"]

    I["Windows Defender Firewall<br/>Temporary IP Block"]

    A -->|"RDP test traffic"| B
    B --> C
    B --> D
    C --> E
    D --> E
    E -->|"Security telemetry"| F
    F --> G
    G -->|"Rule 100100 triggered"| H
    H -->|"Local response"| I
    I -->|"Blocks source IP for 300 seconds"| A
```

### Architecture Explanation

1. **Kali Linux:** Acts as the test source in the isolated lab.
2. **Windows 10:** Acts as the monitored endpoint.
3. **Sysmon:** Provides network connection telemetry.
4. **Windows Security Logs:** Record authentication-related events.
5. **Wazuh Agent:** Collects and forwards endpoint events.
6. **Ubuntu WSL:** Hosts the Wazuh Manager.
7. **Custom Rule 100100:** Detects five failed authentication events from the same source IP within 60 seconds.
8. **Active Response:** Invokes the configured `netsh` command.
9. **Windows Firewall:** Temporarily blocks the detected source IP for 300 seconds.

### Technologies Used

- Wazuh Manager 4.14.5
- Wazuh Windows Agent
- Windows 10
- Kali Linux
- Sysmon
- Windows Security Event Logs
- Windows Defender Firewall
- MITRE ATT&CK Framework

## 3. Windows Endpoint Monitoring

The Windows 10 machine was connected to the Wazuh Manager through the Wazuh Windows Agent.

The agent was configured to collect Windows Security Event Logs from the Security channel.

Sysmon was also used to collect network connection telemetry.

### Important Events Monitored

| Event ID | Description |
|---|---|
| 4625 | Failed logon attempt |
| 4776 | Credential validation |
| Sysmon Event ID 3 | Network connection |

These events provide visibility into authentication failures and associated network activity.

## 4. Detection Rule Configuration

A custom Wazuh rule was created to identify repeated Windows authentication failures from the same source IP address.

### Custom Rule Details

| Parameter | Value |
|---|---|
| Rule ID | 100100 |
| Severity | Level 12 |
| Parent Rule | 60122 |
| Frequency | 5 events |
| Timeframe | 60 seconds |
| Correlation Field | win.eventdata.ipAddress |
| MITRE Technique | T1110 – Brute Force |

### Detection Rule

```xml
<rule id="100100" level="12" frequency="5" timeframe="60">
    <if_matched_sid>60122</if_matched_sid>
    <same_field>win.eventdata.ipAddress</same_field>
    <description>Five Windows logon failures from the same source IP within 60 seconds.</description>
    <mitre>
        <id>T1110</id>
    </mitre>
    <group>authentication_failed,brute_force,</group>
</rule>
```

### Detection Logic

1. Wazuh receives Windows failed authentication events.
2. Built-in rule 60122 identifies matching failed logon events.
3. The custom rule correlates events sharing the same source IP.
4. Five matching events within 60 seconds trigger custom rule 100100.
5. Wazuh generates a Level 12 alert.

## 5. Active Response Configuration

Wazuh Active Response was configured to execute the `netsh` command locally on the Windows endpoint when custom rule 100100 triggers.

### Configuration

```xml
<active-response>
    <disabled>no</disabled>
    <command>netsh</command>
    <location>local</location>
    <rules_id>100100</rules_id>
    <timeout>300</timeout>
</active-response>
```

### Configuration Explanation

| Setting | Description |
|---|---|
| disabled | `no` enables the response. |
| command | References the configured `netsh` command. |
| location | Executes the response locally. |
| rules_id | Associates the response with rule 100100. |
| timeout | Sets the temporary response duration to 300 seconds. |

The configured Windows Active Response command uses Windows Firewall to block the detected source IP.

## 6. Testing and Validation

The lab was validated using controlled testing between the Kali Linux test machine and the Windows 10 monitored endpoint.

The following evidence was collected:

### A. Authentication Monitoring

- Windows Event ID 4625 was observed in the Security event logs.
- Windows Event ID 4776 was collected.
- Sysmon Event ID 3 provided network connection information, including connections involving destination port 3389.
- Wazuh built-in rules processed the collected events.

### B. Custom Detection

- Custom rule 100100 was successfully triggered.
- A Level 12 alert was generated.
- The alert contained the relevant source IP information.

### C. Automated Response

- Wazuh invoked the configured Active Response.
- Windows Firewall rules were verified on the endpoint.
- The source IP `192.168.0.113` appeared in the temporary blocking rules.
- The temporary firewall block was observed to expire after 300 seconds.

### D. Response Verification

Connectivity was checked during the blocking period and again after the configured timeout.

The firewall configuration and observed connectivity results provided evidence of temporary blocking and subsequent expiry.

## 7. Results

The project successfully demonstrated the following capabilities:

| Test | Result |
|---|---|
| Windows Security Event Collection | Successful |
| Sysmon Network Monitoring | Successful |
| Built-in Wazuh Rule Detection | Successful |
| Custom Rule 100100 Trigger | Successful |
| Level 12 Alert Generation | Successful |
| Active Response Execution | Successful |
| Windows Firewall IP Blocking | Verified |
| Temporary Block Expiry | Verified |

## 8. Detection Scope and Limitations

The custom rule detects repeated Windows authentication failures from the same source IP address. It does not independently establish that every failed authentication event originated from an RDP connection.

Sysmon Event ID 3 network connection records involving destination port 3389 provide additional evidence supporting the RDP context of this lab.

The five-event threshold and 60-second timeframe are specific to this lab configuration. They are not universal production security thresholds.

## 9. Skills Demonstrated

- Wazuh SIEM Configuration
- Windows Endpoint Monitoring
- Windows Event Log Analysis
- Sysmon Configuration and Monitoring
- Custom Detection Rule Development
- Event Correlation
- MITRE ATT&CK Mapping
- Windows Firewall Management
- Automated Incident Response
- Security Alert Investigation

## 10. Conclusion

This project demonstrates a complete defensive monitoring and response workflow using Wazuh.

By combining Windows Security Event Logs, Sysmon telemetry, custom detection logic, and Windows Firewall Active Response, the lab successfully identified repeated authentication failures and demonstrated temporary automated IP blocking.

The project provided practical experience with SIEM monitoring, detection engineering, endpoint visibility, and automated incident response in a controlled home lab environment.
