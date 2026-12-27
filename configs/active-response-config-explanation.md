
# Wazuh Active Response Configuration

This configuration enables Wazuh Active Response to automatically block the source IP address when custom rule `100100` is triggered.

### Configuration Breakdown

| Setting | Purpose |
|---|---|
| `disabled: no` | Enables this Active Response configuration. |
| `command: netsh` | Uses the configured Windows `netsh` command to manage firewall blocking. |
| `location: local` | Executes the response locally on the monitored endpoint. |
| `rules_id: 100100` | Triggers the response when custom rule `100100` fires. |
| `timeout: 300` | Keeps the temporary block active for 300 seconds (5 minutes). |

### Expected Result

When Wazuh detects five failed Windows logon events from the same source IP within 60 seconds, rule `100100` triggers the Active Response. The configured response blocks that source IP through Windows Firewall. The temporary block expires after five minutes.

**Purpose:** Automate incident response and reduce the risk of repeated unauthorized login attempts.
