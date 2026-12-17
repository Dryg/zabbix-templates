# IBM FlashSystem by HTTP – Zabbix template

Monitors IBM FlashSystem arrays (IBM Storage Virtualize) through the REST API: hardware health, unfixed event log alerts, pool capacity, drive wear and system/node performance.
Everything goes over HTTPS to port 7443 of the management address. No SSH, no SNMP and nothing on the array: two Script items on the Zabbix server/proxy call the API, and dependent items plus low-level discovery do the rest.

| | |
|---|---|
| Template | `IBM FlashSystem by HTTP` (group `Templates/SAN`) |
| File | `template_san_ibm_flashsystem_http.yaml` (export format 7.0, imports on Zabbix 7.0 – **8.0 LTS**) |
| Storage Virtualize | 8.x and 9.1 (REST API `/rest/v1`, fallback `/rest` for older 8.x) |
| Tested on | _pending – see the main README_ |
| Collectors | `fs.status.get` every 5 min (minutes 0, 5, 10, …), `fs.drive.get` hourly (minute 2) |

## What is monitored

| Area | Discovery | Per entity |
|---|---|---|
| **System** | – | name, code level, product, status |
| **Node canisters** | per node | status, configuration node |
| **Enclosures, canisters, PSUs, batteries** | per component | status; batteries also charge % and end-of-life warning |
| **Drives** | per drive | status, use (member/spare/failed/candidate), failed flag |
| **Drive wear** | per flash drive (hourly) | write endurance used %, replacement date |
| **Arrays** | per array | status, RAID status (rebuilding/degraded), redundancy, spare protection |
| **FC / Ethernet ports** | per port that was up at discovery | link up, speed |
| **Event log** | per unfixed alert | one problem per alert, closes when the alert is marked fixed |
| **Pools** | per pool | logical and physical capacity/used/%, data reduction ratio, overallocation, status |
| **MDisks** | per MDisk | status |
| **Performance** | system + per node | IOPS, throughput, volume and drive latency (read/write), CPU, write cache, FC throughput; system level also 5-min peaks |
| **Collectors** | – | API status, login and collection time, warnings, errors |

Volumes are not discovered one by one: a FlashSystem often has hundreds of them and their state is already covered by pools, arrays, MDisks and the event log.

## Problems (defaults)

Status triggers follow the array's own view: anything not `online` is a problem. Performance triggers use the average over `{$FS.PERF.TIME}` (15 min) and recover below 80 % of the threshold, so they do not flap. All thresholds are macros.

| Area | Condition | Severity |
|---|---|---|
| Status collector | login/transport failed in 2 runs in a row | High |
| Status collector | no data for `{$FS.NODATA.TIME}` (15 min) | Average |
| Status collector | warnings (a single command failed) | Info |
| Drive wear collector | failed in 2 runs / no data for 3 h / warnings (also when it stopped at its time budget) | Average / Average / Info |
| System | no node canister online | High |
| Node canister | offline or service | High |
| Node canister | degraded | Average |
| Enclosure, canister, PSU, battery | not online | High |
| Battery | end-of-life warning | Warning |
| Drive | failed or offline | High |
| Drive | degraded | Average |
| Drive wear | ≥ 80 % / ≥ 95 % | Warning / High |
| Array | degraded, syncing or rebuilding (initializing and expanding arrays are fully redundant and not a problem) | High |
| Array | spare protection below goal | Average |
| MDisk | offline / degraded | High / Average |
| Port | down for 5 min (was up at discovery) | Average |
| Event log | unfixed alert with an error code | High |
| Event log | unfixed alert without an error code | Warning |
| Pool (higher of logical and physical %) | > 80 % / > 90 % | Warning / High |
| Pool | forecast full in < 30 days (7-day trend) | Warning |
| Pool | not online | High |
| Volume read or write latency (system, node) | > 5 ms / > 20 ms | Warning / High |
| CPU (system, node) | > 80 % / > 90 % | Warning / High |
| Write cache fullness (system, node) | > 80 % | Warning |

Every entity problem depends on the collector problems, so an API outage gives one problem, not one per component.

**Why the higher of logical and physical?** With FlashCore Modules or data reduction pools the physical (compressed) capacity can run out while the logical pool still looks half empty. When that happens volumes go offline. The trigger watches whichever is fuller.

## Quick start

1. **Create a monitoring user on the array** – see [Array account](#array-account).
2. **Trust the array certificate** on the Zabbix server/proxy. The template tells Zabbix to verify the certificate and the host name against the system CA store (`{$FS.TLS.VERIFY}` = 1; Zabbix itself does not verify unless asked to). The array usually has a self-signed certificate. Export it (or the CA that signed it) and on RHEL run:
   ```bash
   cp fs5200-ca.crt /etc/pki/ca-trust/source/anchors/
   update-ca-trust
   systemctl restart zabbix-server   # or zabbix-proxy
   ```
   The certificate must match the name used in `{$FS.API.URL}`. Setting `{$FS.TLS.VERIFY}` to 0 skips the check, but then the API password is sent to whatever answers on port 7443 – use it only for a first test.
3. **Import** `template_san_ibm_flashsystem_http.yaml` (*Data collection → Templates → Import*).
4. **Create a host** (e.g. `fs5200-01`, no interface needed), assign it to the server/proxy that can reach port 7443, link `IBM FlashSystem by HTTP` and set:
   - `{$FS.API.URL}` – e.g. `https://fs5200.example.com:7443` (no `/rest`)
   - `{$FS.API.USERNAME}`
   - `{$FS.API.PASSWORD}` (secret macro)
5. Within 5 minutes check *Monitoring → Latest data*: `FlashSystem: API status` = 1 and `FlashSystem: Collector warnings` empty. Discovery creates nodes, drives, pools and ports after the first run; drive wear appears at minute 2 of the next hour.

## Array account

- Create a local user in a user group with the **Monitor** role (*Access → Users by Group*). Monitor can run every `ls` command the template uses and cannot change anything.
- The template never runs a command that changes the configuration.
- Exclude the account from multi-factor authentication; the API login is non-interactive.

## How it works

### API calls

| Collector | Calls (in order) |
|---|---|
| `fs.status.get` | `POST /rest/v1/auth` → `lssystem`, `lsnodecanister`, `lsenclosure`, `lsenclosurecanister`, `lsenclosurepsu`, `lsenclosurebattery`, `lsdrive`, `lsarray`, `lsarraymember`, `lsportfc`, `lsportethernet` (or `lsportip` on older code levels), `lseventlog` (unfixed alerts only), `lsmdiskgrp -bytes`, `lsmdisk -bytes`, `lssystemstats`, `lsnodecanisterstats` |
| `fs.drive.get` | `POST /rest/v1/auth` → `lsdrive` → `lsdrive <id>` for every drive in use |

The status collector also calls `lsarray <id>` for each distributed array.

If `/rest/v1/auth` returns 404, the collector uses `/rest/auth` (older 8.x code levels).

A failing command becomes a warning (Info problem) and its section is left out of the output: its items keep their last values and discovered entities are kept, instead of being reported as gone or offline. A failed login or no connection sets `FlashSystem: API status` to 0 and sends no sections at all.

For distributed arrays the status collector also reads `lsarray <id>` (rebuild areas available vs. goal); that detail is not in the list view.

The drive wear collector makes one request per drive. It stops reading details at 80 % of `{$FS.DRIVE.TIMEOUT}` and reports a warning, so a large array returns partial data instead of timing out.

### Limits of the REST API

Storage Virtualize limits the API to 3 requests per second on `/auth` and 10 per second on commands (HTTP 429 above that), and limits active connections per cluster. The template therefore:

- sends requests one at a time, at least 110 ms apart, and retries a 429 once after 1 s;
- logs in about 13 times an hour (12 status runs + 1 drive run);
- runs the two collectors on fixed schedules (`0;m/5` and `0;m2`) so they never start together.

Each login creates a token that stays valid for its lifetime (1 hour by default). If other tools use the REST API of the same array (IBM Storage Insights, backup snapshot integrations, scripts) and you see HTTP 429 or connection errors, shorten the REST API token lifetime on the array with `chsecurity` (minimum 10 minutes; `lssecurity` shows the current value) or reduce the schedule of the status collector.

To change the schedules, edit the *Update interval* of the two Script items (e.g. `0;m/10` for every 10 minutes). Keep them on different minutes.

### Performance values

`lssystemstats` and `lsnodecanisterstats` return the current value and the peak of the last 5 minutes. The template stores both at system level (`… (5 min peak)` items) and the current value per node. Throughput is converted from MB/s to B/s. Statistics the code level does not provide stay empty.

### Event log

Each unfixed alert becomes its own discovered entity with one problem, so a new alert raises a new problem even while an older one is open. The problem closes when the alert is marked as fixed on the array (or the event is cleared). Alerts with an error code are High, alerts without one are Warning. To ignore old alerts nobody will fix, put their error codes into `{$FS.EVENT.ERRCODE.NOT_MATCHES}`, e.g. `^(1690|2030)$`.

## Macros

| Macro | Default | Description |
|---|---|---|
| `{$FS.API.URL}` | `https://fs5200.example.com:7443` | Management address of the array with port 7443, without /rest. |
| `{$FS.API.USERNAME}` | – | Storage Virtualize user with the Monitor role. |
| `{$FS.API.PASSWORD}` | (secret) | Password of the API user. |
| `{$FS.HTTP.PROXY}` | – | Optional HTTP proxy for the API, e.g. http://proxy:3128. |
| `{$FS.TLS.VERIFY}` | `1` | 1 – verify the array TLS certificate and host name (recommended), 0 – do not verify. |
| `{$FS.API.TIMEOUT}` | `30s` | Timeout of the status collector script. |
| `{$FS.DRIVE.TIMEOUT}` | `120s` | Timeout of the drive wear collector; it stops reading drive details at 80 % of it. |
| `{$FS.NODATA.TIME}` | `15m` | No data from the status collector for this long raises a problem. |
| `{$FS.DRIVE.NODATA.TIME}` | `3h` | No data from the hourly drive wear collector for this long raises a problem. |
| `{$FS.DRIVE.WEAR.WARN}` | `80` | Drive write endurance used (%) – Warning. |
| `{$FS.DRIVE.WEAR.HIGH}` | `95` | Drive write endurance used (%) – High. |
| `{$FS.POOL.PUSED.WARN}` | `80` | Pool usage (%), higher of logical and physical – Warning. Context: pool name. |
| `{$FS.POOL.PUSED.HIGH}` | `90` | Pool usage (%), higher of logical and physical – High. Context: pool name. |
| `{$FS.POOL.TIMELEFT}` | `30d` | Warning when the pool is forecast to be full within this time (trend of the last 7 days). |
| `{$FS.LATENCY.WARN}` | `5` | Volume read/write latency (ms), average over `{$FS.PERF.TIME}` – Warning. |
| `{$FS.LATENCY.HIGH}` | `20` | Volume read/write latency (ms), average over `{$FS.PERF.TIME}` – High. |
| `{$FS.CPU.WARN}` | `80` | CPU utilization (%), average over `{$FS.PERF.TIME}` – Warning. |
| `{$FS.CPU.HIGH}` | `90` | CPU utilization (%), average over `{$FS.PERF.TIME}` – High. |
| `{$FS.CACHE.WRITE.WARN}` | `80` | Write cache fullness (%), average over `{$FS.PERF.TIME}` – Warning. |
| `{$FS.PERF.TIME}` | `15m` | Averaging window of the performance triggers. |
| `{$FS.EVENT.ERRCODE.NOT_MATCHES}` | `CHANGE_IF_NEEDED` | Regex of event error codes to ignore (e.g. old alerts nobody will fix). |
| `{$FS.LLD.POOL.NAME.MATCHES}` | `.*` | Discover pools whose name matches. |
| `{$FS.LLD.POOL.NAME.NOT_MATCHES}` | `CHANGE_IF_NEEDED` | Do not discover pools whose name matches. |
| `{$FS.LLD.PORT.NAME.NOT_MATCHES}` | `CHANGE_IF_NEEDED` | Do not discover ports whose name matches, e.g. `node1 FC port 4`. |

Pool thresholds support context, e.g. `{$FS.POOL.PUSED.WARN:"Pool0"}` = `70`.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `API status` = 0, error `Login failed: HTTP 401/403` | Wrong user or password, or the user is locked. |
| Error mentions SSL / certificate | The Zabbix server/proxy does not trust the array certificate, or the name in `{$FS.API.URL}` does not match it (step 2 of the quick start). |
| Warning `drive details incomplete: time budget` | The array answers slowly; raise `{$FS.DRIVE.TIMEOUT}` (max 600s). |
| Error `Couldn't connect to server` | Port 7443 is blocked between the Zabbix server/proxy and the array management IP. |
| Warnings with `HTTP 429` | Too many API requests on the array – see [Limits of the REST API](#limits-of-the-rest-api). |
| Warnings with `HTTP 404` for one command | The code level does not have that command; only that section stays empty. |
| A port went down and the problem disappeared after 7 days | Ports that stay down are removed by discovery after 7 days. Fix the port or exclude it with `{$FS.LLD.PORT.NAME.NOT_MATCHES}`. |

The array's API explorer (`https://<array>:7443/rest/explorer/`) shows every command and its fields for the installed code level.
