# Two-VM SOC Lab | Wazuh, NetAlertX & Grafana

Tejas Dange · Cybersecurity lab project

[Watch the live demo](https://youtu.be/q5vtPyu48b8?si=nXmY8X_jyJNpYuUe) ·
[Read the 29-page runbook](Tejas_Dange_SOC_Lab_Detailed_Runbook.pdf) ·
[View the short project overview](Tejas_Dange_SOC_Lab_Implementation_Guide.pdf)

I built a two-VM security monitoring lab to trace a Windows file change
from the endpoint to a Grafana dashboard and display the lab's device
inventory alongside the alerts.

![Two-VM SOC lab architecture and data flow](SOC_Lab_Technical_Poster.png)

## What I built

- **Kali Linux VM:** Ran the Wazuh Manager, Indexer, and Dashboard in Docker.
  Ran NetAlertX to discover devices on the private VMware network.
- **Windows 10 VM:** Configured a Wazuh agent to monitor a dedicated test
  folder. Ran Grafana to display file alerts and device inventory.
- **Data connections:** Connected Grafana to the Wazuh Indexer over HTTPS
  using a read-only account, and to the NetAlertX API using a bearer token.

## What I verified live

I created, modified, and deleted the same Windows test file. Wazuh
generated rules **554**, **550**, and **553**. I traced the alerts from
the Wazuh Manager's JSON log to Grafana and matched the Windows VM's IP
across NetAlertX and the Grafana inventory panel.

## What I learned from troubleshooting

- Validated the NetAlertX Compose file and corrected YAML and file-path errors.
- Diagnosed rejected API tokens and separated network reachability from authentication.
- Resolved Wazuh Indexer credential and permission errors while keeping TLS verification enabled.
- Rebuilt Grafana panels and verified that saved queries returned fresh lab data.

The verified build covers Wazuh, NetAlertX, and Grafana. Airia was deferred.
