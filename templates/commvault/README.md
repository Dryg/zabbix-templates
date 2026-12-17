# Commvault by HTTP – Zabbix template

Monitors Commvault backup jobs, scheduled admin jobs and backup infrastructure through the Commvault REST API.
Nothing is installed on the CommServe: two Script items on the Zabbix server/proxy call the API, and dependent items plus low-level discovery do the rest.

| | |
|---|---|
| Template | `Commvault by HTTP` (group `Templates/Applications`) |
| File | `template_app_commvault_http.yaml` (export format 7.0, imported and converted by Zabbix 7.0 / 7.2 / 7.4 / **8.0 LTS**) |
| Commvault | 11.40 or later, customer-managed (on-prem) |
| Tested on | Zabbix 8.0 LTS, Commvault 11.40 |
| Collectors | `cv.jobs.get` every 15 min, `cv.infra.get` every 1 h |

## What is monitored

| Area | Discovery | Per entity | Triggers |
|---|---|---|---|
| **VM backups** | One entity per VM (VSA child jobs, VM inventory) | last job status, last end, last success, details | Failed/Killed (High), Completed w/ errors (Warning), no success within RPO (High) |
| **VM groups** | Hypervisor subclient × backup class (`data`, `synthfull`) | as above + running time, waiting flag, active job details | as above + running too long (Average), pending/waiting too long (Average) |
| **Agent subclients** | File system, SQL Server, Oracle, PostgreSQL, … × class (`data`, `log`, `synthfull`) | as VM groups | as VM groups |
| **Admin jobs** | Operation × storage policy: Aux Copy, DR Backup, Data Aging, Data/DDB Verification, DDB operations, Space Reclamation | as VM groups | as VM groups |
| **MediaAgents** | All MediaAgents | status, offline reason | Offline (High), Maintenance (Info) |
| **Clients** | Configured servers | network readiness | Offline (Average) |
| **Disk storage pools** | All disk pools | total, free, % used, status | > 95 % (High), > 85 % (Warning), offline (Average) |
| **Collector / API** | – | API status, login time, collection time, errors, warnings | API unavailable (High), no data (Average), collector warnings (Info) |

Overview items (finished jobs in the last 24 h by status, active jobs, entities with problems) feed the template dashboard **Commvault overview**.

## Quick start

1. **Create an API user in Commvault** – see [Commvault account](#commvault-account).
2. **Trust the Command Center certificate** on the Zabbix server/proxy. The template tells Zabbix to verify the certificate and the host name against the system CA store (`{$CV.TLS.VERIFY}` = 1; Zabbix itself does not verify unless asked to). Check it from the server/proxy with `curl -sS -o /dev/null -w '%{http_code}\n' https://commserve.example.com/commandcenter/api/` (no `-k`): an HTTP code means the certificate is trusted, `SSL certificate problem` means the CA is missing. To add it on RHEL:
   ```bash
   cp internal-root-ca.crt /etc/pki/ca-trust/source/anchors/
   update-ca-trust
   systemctl restart zabbix-server   # or zabbix-proxy
   ```
   Setting `{$CV.TLS.VERIFY}` to 0 skips the check, but then the API password is sent to whatever answers at `{$CV.API.URL}` – use it only for a first test.
3. **Import** `template_app_commvault_http.yaml` (*Data collection → Templates → Import*).
4. **Create a host** (e.g. `commserve01`, no interface needed), assign it to the proxy that can reach the API, link `Commvault by HTTP` and set at least:
   - `{$CV.API.URL}` – e.g. `https://commserve.example.com/commandcenter/api` (Web Server: `/webconsole/api`)
   - `{$CV.API.USERNAME}`
   - `{$CV.API.PASSWORD}` (secret macro)
5. Check *Monitoring → Latest data*: `Commvault: API status` = OK, `Commvault: Job collector warnings` empty. Discovery creates entities after the first poll.

## Commvault account

- Create a dedicated service account (local user or AD user). AD users log in with an e-mail address or `DOMAIN\user`; `{$CV.API.DOMAIN}` fills the optional `domain` field of `POST /Login`.
- Give it a role that contains **only the View permission**, associated with the CommCell (all clients, storage, MediaAgents). The template never changes anything in Commvault.
- Exclude the account from MFA/TOTP – the API login is non-interactive.
- Commvault may send a "login from a new device" e-mail after the first login from the Zabbix server; that is expected once per collector host.
- The password is sent Base64-encoded to `POST /Login`, as the Commvault API requires. Use HTTPS only.

## How it works

### API calls

| Collector | Calls (in order) |
|---|---|
| `cv.jobs.get` | `POST /Login` → `GET /VM` (paged, `PagingInfo`) → `GET /Job` backup jobs (paged, `limit`/`offset`) → `GET /Job` admin jobs → `POST /Logout` |
| `cv.infra.get` | `POST /Login` → `GET /V4/MediaAgent` (fallback `/MediaAgent`) → `GET /V4/Storage/Disk` → `GET /V4/Servers?showOnlyInfrastructureMachines=0` → `POST /Logout` |

`GET /Job` is called with `jobCategory=All` (finished + active) and:

| Call | `completedJobLookupTime` | `jobFilter` |
|---|---|---|
| Backup jobs | `{$CV.JOBS.BACKUP.LOOKBACK}` = 48h | `4,14,59` – Backup, Synthetic Full, Snap Backup |
| Admin jobs | `{$CV.JOBS.ADMIN.LOOKBACK}` = 14d | `10,11,13,104,82,100,115` – Data Aging, DR Backup, Aux Copy (2 types), Data Verification, DDB operations, Space Reclamation |

Errors are isolated: a failing VM inventory, admin job call or infrastructure endpoint becomes a warning (Info trigger) and only that section stops updating. Login or backup job failure sets `Commvault: API status` to 0.

### Entity model

- **Backup level classes.** Jobs of one subclient are split into `data` (full/incremental/differential), `log` (transaction/archive log) and `synthfull`. A failed full SQL backup is therefore not "repaired" by the next successful log backup an hour later, and weekly synthetic fulls get their own RPO.
- **VMs.** With VSA Indexing V2 every VM gets a child job. A job is treated as a VM child job when it has `vsaParentJobID > 0` or its client is a VM from `GET /VM`. Per-VM status uses `data`-class child jobs; parent jobs ("VM Admin") build the VM group entities. VMs without child jobs (Indexing V1) fall back to `bkpEndTime` from the VM inventory for RPO; their failures are visible at VM group level only.
- **Last job status** = status of the newest finished job (by end time). **Last success** = end time of the newest job that ended Completed, Completed w/ warnings or – with `{$CV.RPO.CWE_AS_SUCCESS}=1` – Completed w/ errors.
- **Running too long** uses the longest running job; **waiting** is 1 while any job is Pending, Waiting, Queued, Suspended or Interrupted, and the trigger requires it for the whole `{$CV.JOB.WAITING.MAX}` period.

### Discovery lifecycle

Entities are discovered from jobs inside the lookback window (VMs also from the inventory when backed up within `{$CV.VM.INVENTORY.MAX_AGE}` = 14d).
When an entity has no job in the window it becomes a *lost resource*: its items stay **enabled** and keep their last values for **14 days**, then they are deleted.
This is what makes the RPO trigger work for subclients that stop running and for jobs that run less often than the lookback window (e.g. weekly DDB verification): `Last successful job end time` keeps its value and `now() - last success` keeps growing.

Pulling 14 days of all backup jobs every 15 minutes would be tens of MB per poll; the 48 h window plus the 14-day lost-resource period gives the same result at a fraction of the load.

### Problem lifecycle

| Trigger | Fires | Resolves |
|---|---|---|
| Last job failed or was killed | Last finished job is Failed, Failed to Start or Killed | Next job finishes with another status |
| Last job completed with errors | Completed w/ one or more errors, or Committed | Next job finishes with another status |
| No successful job within RPO | `now() - last success > RPO` | A successful job finishes |
| Job running too long | Running longer than `{$CV.JOB.RUNNING.MAX}` | Job finishes / runtime below threshold |
| Job pending or waiting too long | Waiting for the whole `{$CV.JOB.WAITING.MAX}` | Job leaves the waiting state |

All entity triggers depend on *API unavailable* and *No data from the job collector*, so an API outage does not flood the problem list with RPO alarms. Failed, CWE and RPO problems can be closed manually.

"Completed w/ one or more warnings" is treated as success and raises no problem.

## Macros

### Connection and collection

| Macro | Default | Description |
|---|---|---|
| `{$CV.API.URL}` | `https://commserve.example.com/commandcenter/api` | API base URL |
| `{$CV.API.USERNAME}` | – | API user |
| `{$CV.API.PASSWORD}` | – (secret) | API password |
| `{$CV.API.DOMAIN}` | – | Optional `domain` for `POST /Login` |
| `{$CV.API.PROXY}` | – | Optional HTTP proxy |
| `{$CV.TLS.VERIFY}` | `1` | Verify the TLS certificate and host name (1) or not (0) |
| `{$CV.API.TIMEOUT}` | `120s` | Script timeout (max 600s) |
| `{$CV.API.PAGE_SIZE}` | `1000` | Records per page |
| `{$CV.API.MAX_PAGES}` | `50` | Page limit per call (a warning is raised when reached) |
| `{$CV.JOBS.INTERVAL}` | `15m` | Job collector interval |
| `{$CV.INFRA.INTERVAL}` | `1h` | Infrastructure collector interval |
| `{$CV.NODATA.TIMEOUT}` | `1h` | No-data trigger period |
| `{$CV.JOBS.BACKUP.LOOKBACK}` | `48h` | Finished backup jobs window |
| `{$CV.JOBS.ADMIN.LOOKBACK}` | `14d` | Finished admin jobs window |
| `{$CV.JOBS.BACKUP.FILTER}` | `4,14,59` | `jobFilter` for backup jobs |
| `{$CV.JOBS.ADMIN.FILTER}` | `10,11,13,104,82,100,115` | `jobFilter` for admin jobs; empty disables admin jobs |
| `{$CV.VM.INVENTORY.ENABLED}` | `1` | Use `GET /VM` |
| `{$CV.VM.INVENTORY.MAX_AGE}` | `14d` | Inventory VMs older than this are not discovered |
| `{$CV.INFRA.MEDIAAGENTS.ENABLED}` / `.STORAGE.` / `.SERVERS.` | `1` | Enable infrastructure sections |

### Thresholds

| Macro | Default | Context |
|---|---|---|
| `{$CV.RPO.VM}` | `26h` | VM name |
| `{$CV.RPO.VMGROUP}` | `26h`; `regex:"synthfull]$"` → `8d` | `<hypervisor> / <group> [class]` |
| `{$CV.RPO.AGENT}` | `26h`; `regex:"synthfull]$"` → `8d` | `<client> / <agent> / <instance> / <backupset> / <subclient> [class]` (default instance/backupset names are omitted) |
| `{$CV.RPO.ADMIN}` | `26h`; `regex:"(?i)verification\|reclamation\|ddb"` → `8d` | `<operation> / <storage policy>` |
| `{$CV.RPO.CWE_AS_SUCCESS}` | `1` | – |
| `{$CV.JOB.RUNNING.MAX}` | `8h`; `regex:"(?i)aux\|verification\|reclamation"` → `24h` | entity name (as above) |
| `{$CV.JOB.WAITING.MAX}` | `2h` | – |
| `{$CV.STORAGE.PUSED.MAX.WARN}` | `85` | pool name |
| `{$CV.STORAGE.PUSED.MAX.HIGH}` | `95` | pool name |

The exact context string of an entity is in the item names and in the LLD macro `{#CV.CONTEXT}` (*Discovery rules → Test*).

### Discovery filters

`{$CV.LLD.FILTER.<X>.MATCHES}` (default `.*`) and `{$CV.LLD.FILTER.<X>.NOT_MATCHES}` (default `CHANGE_IF_NEEDED`) for `VM.NAME`, `VM.GROUP`, `VMGROUP.NAME`, `AGENT.CLIENT`, `AGENT.APP`, `ADMIN.OPERATION`, `MA.NAME`, `CLIENT.NAME`, `STORAGE.NAME`.

## Tuning examples

Set these on the host, not in the template:

```text
# Transaction log backups every hour -> alert after 4 h without a successful log backup
{$CV.RPO.AGENT:regex:"log]$"}                          = 4h

# One subclient backed up only on Sundays
{$CV.RPO.AGENT:"fs01 / Windows File System / archive [data]"} = 8d

# Big VM group with a long backup window
{$CV.JOB.RUNNING.MAX:"vcenter01 / Prod-Large [data]"}  = 14h

# Do not discover test VMs and the VDI pool
{$CV.LLD.FILTER.VM.NAME.NOT_MATCHES}                   = ^(test-|vdi-)

# Do not monitor CommServe/MediaAgent clients as "clients"
{$CV.LLD.FILTER.CLIENT.NAME.NOT_MATCHES}               = ^(cs01|ma0[1-3])$
```

**Large environments.** Watch `Commvault: Job collection duration`. If it approaches `{$CV.API.TIMEOUT}`, raise the timeout (max 600s), shorten `{$CV.JOBS.BACKUP.LOOKBACK}` (not below the longest daily RPO + a few hours) or run the host on a Zabbix proxy close to the CommServe.

## Assumptions to verify

- **`jobEndTime` in `GET /Job`.** When missing, the end time is derived from `jobStartTime + jobElapsedTime`, then `lastUpdateTime`.
- **`vsaParentJobID` / VM child jobs.** Without the field, child jobs are recognised only by matching the VM inventory; keep `{$CV.VM.INVENTORY.ENABLED}=1`.
- **Storage capacity unit.** `/V4/Storage/Disk` documents `capacity` and `freeSpace` in MB; the template multiplies by 1048576. % used does not depend on the unit. Cloud libraries (`/V4/Storage/Cloud`) are not covered.
- **`networkReadiness`** in `/V4/Servers` – if your release does not return it, clients show *Unknown* and no trigger fires; disable the section with `{$CV.INFRA.SERVERS.ENABLED}=0`.
- **`GET /Job` is marked deprecated** in the newest API reference in favour of `Jobs/history` / `Jobs/active`. It is still available in 11.40+; the response shape (`jobs[].jobSummary`) is the same, so a future switch only touches `fetchJobs()` in the `Commvault: Get job data` script.
- **RPO starts after the first success.** An entity that has had no successful job since it was discovered has no "last success" value; it is covered by the Failed trigger until then.
- **Unknown job status strings** are mapped to `7 Other` and raise no problem.

## Troubleshooting

| Symptom | Check |
|---|---|
| API status = Unavailable | `Commvault: Job collector error` – login failure, HTTP code, TLS error |
| `SSL certificate problem` | CA not in the system store of the Zabbix server/proxy (step 2 of quick start) |
| No data trigger | Script timeout – compare `Job collection duration` with `{$CV.API.TIMEOUT}`; Zabbix log (`DebugLevel=4` shows the `[Commvault]` lines) |
| Warning "job list truncated" | Raise `{$CV.API.MAX_PAGES}` or `{$CV.API.PAGE_SIZE}` |
| Entities missing | Role associations of the API user; discovery filters; `{#CV.*}` values via *Discovery rule → Test* |
| Child jobs shown as VM groups | `GET /VM` failing (see collector warnings) and no `vsaParentJobID` in job summaries |

The collector scripts can be run outside Zabbix with `zabbix_js`. Copy the script from the `Commvault: Get job data` item (*Parameters → Script*) to `cv_jobs.js` and pass the parameters from a file, which keeps the password out of the shell history:

```bash
cat > /root/cv_params.json <<'EOF'
{"url":"https://commserve.example.com/commandcenter/api","username":"svc_zabbix","password":"...",
 "domain":"","proxy":"","page_size":"1000","max_pages":"50","backup_lookback":"48h","admin_lookback":"14d",
 "backup_filter":"4,14,59","admin_filter":"10,11,13,104,82,100,115","vm_inventory":"1","vm_max_age":"14d",
 "cwe_as_success":"1"}
EOF
chmod 600 /root/cv_params.json
zabbix_js -s cv_jobs.js -i /root/cv_params.json -t 120 | python3 -m json.tool | less
```

## Files

| File | Purpose |
|---|---|
| `template_app_commvault_http.yaml` | Template to import |
