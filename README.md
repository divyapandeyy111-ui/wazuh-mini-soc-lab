# mini-soc-wazuh-project

Practical home SOC lab built with [Wazuh](https://wazuh.com/) to practice log ingestion, rule-based detection, adversary simulation, and automated IP containment.

## Lab Setup & Roles
- **Wazuh Server (`10.0.2.3`)**: Central manager running log analysis, File Integrity Monitoring (`syscheck`), host inventory (`syscollector`), custom rule logic (`local_rules.xml`), and Active Response (`firewall-drop` on rule `100100` for `600s`).
- **Monitored Endpoint (`10.0.2.4`)**: Target host running the Wazuh agent and enforcing `iptables` firewall rules.
- **Attacker Node (Kali Linux)**: Simulation machine used for reachability checks and SSH attack traffic against the monitored host.

## Repository Artifacts
- **Endpoint & Firewall**: `agent-ossec.txt`, `iptables-rules.txt`, `wazuh-status.txt`
- **Manager & Detection Config**: `manager-ossec.txt`, `wazuh-manager-status.txt`, `local_rules.xml`
- **Simulation Commands**: `kali-commands.txt`

## What This Lab Covers
- End-to-end agent-to-manager telemetry and host visibility
- Integrity checks (`syscheck`) and system inventory (`syscollector`)
- SSH attack simulation and automated `firewall-drop` containment
