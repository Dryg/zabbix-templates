# zabbix-templates

A collection of Zabbix templates.

> [!NOTE]
> **AI-generated content.** The templates, scripts and documentation in this repository were created with the help of AI (Claude by Anthropic) and then reviewed and tested by the author on the versions listed below. They are provided as-is under the MIT license — review them and test in a non-production environment before deploying.

## Templates

| Template | Description | Tested on | Files |
|---|---|---|---|
| [Commvault by HTTP](templates/commvault) | Commvault backup jobs (VMs, VM groups, agent subclients), admin jobs (Aux Copy, DR Backup, Data Aging, DDB verification), MediaAgents, clients and disk storage pools via the Commvault REST API. Two Script items, no agent on the CommServe. | Zabbix 8.0 LTS, Commvault 11.40.47 | [README](templates/commvault/README.md) · [template](templates/commvault/template_app_commvault_http.yaml) |
| [Red Hat Satellite by HTTP](templates/redhat-satellite) | Satellite backend services, repository sync and content view status, Foreman tasks, remote execution jobs, host check-in, errata, subscription manifest and HTTPS certificate expiry via the Foreman/Katello REST API. | Zabbix 8.0 LTS, Red Hat Satellite 6.19 | [README](templates/redhat-satellite/README.md) · [template](templates/redhat-satellite/template_rh_satellite_by_http.yaml) |
| [IBM FlashSystem by HTTP](templates/ibm-flashsystem) | IBM FlashSystem / Storage Virtualize SAN: node canisters, enclosures, PSUs, batteries, drives and drive wear, arrays, FC/Ethernet ports, unfixed event log alerts, pool capacity (logical and physical) and system/node performance via the REST API (HTTPS 7443). Two Script items, no SSH or SNMP. | _pending_ | [README](templates/ibm-flashsystem/README.md) · [template](templates/ibm-flashsystem/template_san_ibm_flashsystem_http.yaml) |

## Usage

1. Download the template `.yaml` file from its folder.
2. In Zabbix, go to **Data collection → Templates → Import** and select the file.
3. Follow the template's README to set up the API user and host macros, then link the template to a host.

## License

[MIT](LICENSE)
