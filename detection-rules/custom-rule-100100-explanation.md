
# Custom Wazuh Detection Rule – 100100

This custom rule detects repeated Windows authentication failures originating from the same source IP address.

### Rule Configuration Breakdown

| Setting | Purpose |
|---|---|
| `id="100100"` | Unique ID assigned to the custom rule. |
| `level="12"` | Assigns a high severity level to the alert. |
| `frequency="5"` | Requires five matching events. |
| `timeframe="60"` | Evaluates matching events within 60 seconds. |
| `if_matched_sid="60122"` | Uses Wazuh rule 60122 as the parent detection rule for failed Windows logons. |
| `same_field` | Correlates events sharing the same source IP address. |
| `description` | Describes the detected activity. |
| `T1110` | Maps the detection to MITRE ATT&CK Brute Force. |
| `group` | Categorizes the alert as authentication failure and brute-force activity. |

### Detection Logic

1. Wazuh monitors Windows failed authentication events.
2. Parent rule `60122` identifies matching failed logon events.
3. The custom rule correlates events from the same source IP.
4. When five matching failures occur within 60 seconds, rule `100100` generates a Level 12 alert.
5. The alert triggers the configured Active Response.

### MITRE ATT&CK Mapping

- **Tactic:** Credential Access
- **Technique:** T1110 – Brute Force

### Purpose

To identify repeated authentication failures from a single source IP and automatically initiate a defensive response through Wazuh Active Response.

### Detection Scope

This rule detects repeated Windows authentication failures from the same source IP address. It does not independently confirm that every failed login originated from an RDP connection.

Sysmon network connection events (Event ID 3), showing connections to destination port 3389, provide additional evidence supporting the RDP context of this lab.
