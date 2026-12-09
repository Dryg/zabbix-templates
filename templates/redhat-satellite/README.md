# Red Hat Satellite by HTTP – Zabbix template

Monitors Red Hat Satellite 6.18+ through the REST API (Foreman/Katello) with **HTTP agent** items. Dependent items and LLD extract data from a handful of requests. The HTTPS certificate is checked by **Zabbix agent 2** (passive mode) running on the Satellite server.

| | |
|---|---|
| Template | `Red Hat Satellite by HTTP` (group `Templates/Applications`) |
| File | `template_rh_satellite_by_http.yaml` (export format `8.0`) |
| Satellite | 6.18 or later, one organization |
| Tested on | Zabbix 8.0 LTS, Red Hat Satellite 6.19 |

---

## 1. What is monitored

| Area | Source (API) | Interval | Problems (default) |
|---|---|---|---|
| HTTPS port | `net.tcp.service[https]` (simple check) | 1 min | **High** – port not responding for 3 min |
| Backend services | `/api/ping` + LLD per service (candlepin, candlepin_auth, foreman_tasks, katello_events, pulp3, pulp3_content) | 1 min | **High** – service in FAIL state, **High** – Foreman database not active, **Average** – no data from `/api/ping` for 10 min |
| API login | `/katello/api/organizations/{id}` | 5 min | **Average** – no data from authenticated requests for 30 min (expired token, locked user, wrong organization ID) |
| Repositories | `/katello/api/repositories` + LLD per repo | 15 min | **Average** – no successful sync for > 50 h, **Info** – last sync failed |
| Content views | `/katello/api/content_views` + LLD per CV | 15 min | **Average** – last publish/promote failed |
| Foreman tasks | `/foreman_tasks/api/tasks` | 5 min | **Average** – paused tasks, **Warning** – running > 6 h, **Warning** – failed tasks in the last 24 h |
| Remote Execution | `/api/job_invocations` | 5 min | **Warning** – failed jobs in the last 24 h |
| Hosts | `/api/hosts` | 30 min | **Warning** – hosts without check-in > 24 h; graph of hosts by errata status |
| Errata | `/katello/api/errata` (installable) | 30 min | **Warning** – more than 10 Critical errata; graph of security/bugfix/enhancement/Critical |
| Manifest | `/katello/api/organizations/{id}` | 5 min | **Warning** < 30 days, **High** < 7 days |
| HTTPS certificate | agent2 `web.certificate.get` | 1 h | **Warning** < 30 days, **High** < 7 days, **Average** – certificate invalid |

All thresholds and search queries are macros (section 9).

### How repository sync is evaluated

The *Last successful sync* item changes only after a **successful** sync; a failed sync does not overwrite it. An **Average** problem is raised when more than `{$SATELLITE.REPO.SYNC.MAX_AGE}` (50 h) has passed since the last successful sync. A single failed night therefore only produces an **Info** problem. The alert comes when the sync fails two nights in a row or the Sync Plan does not run at all.

LLD discovers only Library repositories that have an upstream URL and belong to a product with a Sync Plan. Repositories without a Sync Plan are skipped, because nobody syncs them automatically. Change this with `{$SATELLITE.LLD.REPO.SYNC_PLAN.MATCHES}`.

---

## 2. Requirements

- Zabbix server/proxy **8.0**. HTTP agent items are run by the server or proxy that monitors the Satellite host.
- Red Hat Satellite **6.18+**, one organization.
- **zabbix-agent2** in passive mode on the Satellite server, and the host has an agent interface (e.g. with the *Linux by Zabbix agent* template). The `web.certificate.get` key is available only in agent 2.
- The root CA that issued the Satellite certificate (e.g. **AD CS**) is in the system trust store:
  - on the Zabbix server/proxy – so the HTTP agent can verify the Satellite certificate,
  - on the Satellite server – so agent2 can verify the certificate (*certificate is invalid* trigger).

---

## 3. API user in Satellite (GUI)

1. **Administer → Users → Create User**
   - **User** tab: Username `zabbix-monitor`, Authorized by **INTERNAL**, set any strong password (it will not be used, login uses a token).
   - **Locations** tab: select **all locations** that contain hosts. Otherwise host counts will be too low.
   - **Organizations** tab: select the monitored organization and set it as *Default on login*.
   - **Roles** tab: *Administrator* **unchecked**, add the **Viewer** role.
   - **Submit**.

2. Personal Access Token:
   **Administer → Users → zabbix-monitor → Personal Access Tokens → Add Personal Access Token**
   - Name: `zabbix`
   - Expires: according to your policy (e.g. 1 year – set yourself a calendar reminder). When the token expires, the *Authenticated API requests are failing* problem is raised.
   - Copy the token right away, it is shown only once.

   If the tab is not visible for another user, log in as `zabbix-monitor` and create the token in **My Account → Personal Access Tokens**.

3. Organization ID: **Administer → Organizations → click the organization**. The ID is the number at the start of the URL, e.g. `/organizations/1-ACME/edit` → `1`.

---

## 4. API test from the Zabbix server/proxy (before import)

Run it on the machine that will poll Satellite (Zabbix server or proxy). The token is read without echo, so it does not end up in the shell history.

```bash
SAT=satellite.example.com      # Satellite FQDN
ORG=1                          # organization ID
USR=zabbix-monitor
read -rs -p "Token: " TOK; echo

api() { curl -sS --fail-with-body -u "$USR:$TOK" -H 'Accept: application/json' -G "https://$SAT$1" "${@:2}"; }

# 1. Services (no login required) – expected "status": "ok"
api /api/ping | python3 -m json.tool | head -40

# 2. Login + manifest – expected name and manifest_expire_days_remaining
api /katello/api/organizations/$ORG | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["name"], d.get("manifest_expire_days_remaining"), d.get("manifest_expiration_date"))'

# 3. Repositories and content views – number of objects
api /katello/api/repositories --data-urlencode "organization_id=$ORG" --data-urlencode per_page=1000 | python3 -c 'import sys,json; print("repos:", json.load(sys.stdin)["subtotal"])'
api /katello/api/content_views --data-urlencode "organization_id=$ORG" --data-urlencode nondefault=true | python3 -c 'import sys,json; print("CVs:", json.load(sys.stdin)["subtotal"])'

# 4. Counters – each one should return a number
cnt() { api "$1" --data-urlencode per_page=1 "${@:2}" | python3 -c 'import sys,json; print(json.load(sys.stdin)["subtotal"])'; }
echo "paused tasks:   $(cnt /foreman_tasks/api/tasks --data-urlencode 'search=state = paused')"
echo "long running:   $(cnt /foreman_tasks/api/tasks --data-urlencode 'search=state = running and started_at < "6 hours ago"')"
echo "failed tasks:   $(cnt /foreman_tasks/api/tasks --data-urlencode 'search=result = error and ended_at > "24 hours ago"')"
echo "failed jobs:    $(cnt /api/job_invocations --data-urlencode 'search=status = failed and started_at > "24 hours ago"')"
echo "hosts total:    $(cnt /api/hosts --data-urlencode organization_id=$ORG --data-urlencode thin=true)"
echo "no check-in:    $(cnt /api/hosts --data-urlencode organization_id=$ORG --data-urlencode thin=true --data-urlencode 'search=last_checkin < "24 hours ago"')"
echo "security hosts: $(cnt /api/hosts --data-urlencode organization_id=$ORG --data-urlencode thin=true --data-urlencode 'search=errata_status = security_needed')"
echo "critical errata:$(cnt /katello/api/errata --data-urlencode organization_id=$ORG --data-urlencode errata_restrict_installable=true --data-urlencode 'search=severity = Critical')"
unset TOK
```

Compare the results with the GUI (e.g. *Hosts → All Hosts*, *Content → Errata* with *Installable* checked). If `hosts total` is lower than what an admin sees in the GUI, the user does not have all locations assigned.

The error `SSL certificate problem: unable to get local issuer certificate` means the CA is not in the trust store – follow section 5.

---

## 5. Trusting the CA (if the test showed an SSL error)

On the Zabbix server/proxy **and** on the Satellite server:

```bash
cp ad-cs-root-ca.crt /etc/pki/ca-trust/source/anchors/
update-ca-trust extract
```

On Satellite, restart the agent afterwards: `systemctl restart zabbix-agent2`.

---

## 6. Template import

1. **Data collection → Templates → Import**.
2. Select `template_rh_satellite_by_http.yaml`, keep the default options (*Create new* / *Update existing*) and click **Import**.
3. The template appears as **Red Hat Satellite by HTTP** in the *Templates/Applications* group.

UUIDs in the file are fixed, so re-importing an updated version updates the template instead of creating a duplicate.

---

## 7. Linking to the Satellite host

1. **Data collection → Hosts → (Satellite host)**.
2. **Templates**: add *Red Hat Satellite by HTTP* (next to the existing Linux template).
3. **Macros → Inherited and host macros**, set on the host level:

   | Macro | Value |
   |---|---|
   | `{$SATELLITE.HOST}` | full Satellite FQDN, matching the certificate CN/SAN |
   | `{$SATELLITE.USER}` | `zabbix-monitor` |
   | `{$SATELLITE.TOKEN}` | token from section 3, type **Secret text** |
   | `{$SATELLITE.ORG.ID}` | organization ID from section 3 |

4. **Update**.

---

## 8. Post-deployment check

1. **Monitoring → Latest data**, filter: Satellite host, tag `component`.
2. On the *Satellite: Get ping*, *Get repositories* and *Get content views* items use **Execute now** to skip waiting for the interval. Discovery runs immediately after a new value.
3. After a few minutes you should see:
   - *Service [candlepin]: Status* etc. = **OK**,
   - *Repo "…": Last sync result / Last successful sync* for each repository with a Sync Plan,
   - *CV "…": Last task result* for each content view,
   - host, errata, task and job counters,
   - *Subscription manifest days remaining* and *HTTPS certificate expires on*.
4. Items without data or in *Not supported* state are covered in section 11.

---

## 9. Macros

| Macro | Default | Description |
|---|---|---|
| `{$SATELLITE.HOST}` | `satellite.example.com` | Satellite FQDN (set on the host) |
| `{$SATELLITE.PORT}` | `443` | HTTPS port |
| `{$SATELLITE.USER}` | `zabbix-monitor` | API user |
| `{$SATELLITE.TOKEN}` | – (secret) | Personal Access Token |
| `{$SATELLITE.ORG.ID}` | `1` | Organization ID |
| `{$SATELLITE.API.PER_PAGE}` | `1000` | Page size for repo/CV lists |
| `{$SATELLITE.PING.NODATA.TIMEOUT}` | `10m` | No data from `/api/ping` |
| `{$SATELLITE.API.NODATA.TIMEOUT}` | `30m` | No data from authenticated requests |
| `{$SATELLITE.REPO.SYNC.MAX_AGE}` | `50h` | Max. time since the last successful sync (supports context, see below) |
| `{$SATELLITE.LLD.REPO.NAME.MATCHES}` / `NOT_MATCHES` | `.*` / `CHANGE_IF_NEEDED` | Repository name filter |
| `{$SATELLITE.LLD.REPO.PRODUCT.MATCHES}` / `NOT_MATCHES` | `.*` / `CHANGE_IF_NEEDED` | Product name filter |
| `{$SATELLITE.LLD.REPO.SYNC_PLAN.MATCHES}` | `.+` | `.+` = only products with a Sync Plan; `.*` = all |
| `{$SATELLITE.LLD.CV.NAME.MATCHES}` / `NOT_MATCHES` | `.*` / `CHANGE_IF_NEEDED` | Content view name filter |
| `{$SATELLITE.TASKS.PAUSED.SEARCH}` | `state = paused` | Paused tasks search |
| `{$SATELLITE.TASKS.PAUSED.MAX}` | `0` | Threshold |
| `{$SATELLITE.TASKS.LONG_RUNNING.SEARCH}` | `state = running and started_at < "6 hours ago"` | Tasks running too long |
| `{$SATELLITE.TASKS.LONG_RUNNING.MAX}` | `0` | Threshold |
| `{$SATELLITE.TASKS.FAILED.SEARCH}` | `result = error and ended_at > "24 hours ago"` | Failed tasks |
| `{$SATELLITE.TASKS.FAILED.MAX}` | `0` | Threshold |
| `{$SATELLITE.REX.FAILED.SEARCH}` | `status = failed and started_at > "24 hours ago"` | Failed REX jobs |
| `{$SATELLITE.REX.FAILED.MAX}` | `0` | Threshold |
| `{$SATELLITE.HOSTS.NO_CHECKIN.SEARCH}` | `last_checkin < "24 hours ago"` | Hosts without check-in |
| `{$SATELLITE.HOSTS.NO_CHECKIN.MAX}` | `0` | Threshold |
| `{$SATELLITE.ERRATA.CRITICAL.MAX}` | `10` | Critical errata threshold (installable) |
| `{$SATELLITE.MANIFEST.EXPIRY.WARN}` / `HIGH` | `30` / `7` | Days until the manifest expires |
| `{$SATELLITE.CERT.EXPIRY.WARN}` / `HIGH` | `30` / `7` | Days until the certificate expires |

`*.SEARCH` macros use the regular Satellite search syntax. You can test them in the GUI first (*Monitor → Satellite Tasks → Tasks*, *Monitor → Jobs*, *Hosts → All Hosts*) and then paste them on the host.

**Different sync age threshold for one repository** – a macro with context equal to the repository label:

```
{$SATELLITE.REPO.SYNC.MAX_AGE:"Red_Hat_Enterprise_Linux_9_for_x86_64_-_BaseOS_Kickstart_9_6"} = 30d
```

The label is shown in *Content → Products → product → repository → Label*.

---

## 10. Triggers

| Trigger | Severity |
|---|---|
| Satellite: HTTPS service is down | High |
| Satellite: Failed to fetch /api/ping | Average (depends on HTTPS down) |
| Satellite: Authenticated API requests are failing | Average (depends on the two above) |
| Satellite: Foreman database is not active | High |
| Satellite: Service [{#SERVICE}] is FAIL | High |
| Satellite: Repo "…": no successful sync for more than 50h | Average |
| Satellite: Repo "…": last sync failed | Info |
| Satellite: CV "…": last publish/promote task failed | Average |
| Satellite: There are paused tasks | Average |
| Satellite: Tasks are running longer than expected | Warning |
| Satellite: Failed tasks detected | Warning |
| Satellite: Failed remote execution jobs detected | Warning |
| Satellite: Hosts are not checking in | Warning |
| Satellite: More than 10 installable Critical errata | Warning |
| Satellite: Subscription manifest expires in less than 30 / 7 days | Warning / High |
| Satellite: HTTPS certificate expires in less than 30 / 7 days | Warning / High |
| Satellite: HTTPS certificate is invalid | Average |

*Failed tasks detected* and *Failed remote execution jobs detected* resolve by themselves once the failed tasks fall outside the 24 h window of the `*.SEARCH` macro.

---

## 11. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| HTTP items *Not supported*: `Response code "401"` | Wrong login/token or the token has expired. Create a new token and update `{$SATELLITE.TOKEN}`. |
| `Response code "403"` on `/foreman_tasks/...` or `/api/job_invocations` | The Viewer role does not include these permissions in this installation. Create a role (e.g. `Zabbix API read`) with `view_foreman_tasks` and `view_job_invocations` and add it to the user. |
| `SSL certificate problem` / `SSL: no alternative certificate subject name matches` | CA missing from the trust store (section 5), or `{$SATELLITE.HOST}` is not the FQDN from the certificate. |
| Host counters = 0 or too low | The user does not have all locations / organizations assigned. |
| No items for some repositories | Product without a Sync Plan or repository without a URL (LLD filter). Set `{$SATELLITE.LLD.REPO.SYNC_PLAN.MATCHES}` = `.*` if they should be monitored. |
| *Last successful sync* has no value | The repository has not synced successfully since it was discovered (e.g. sync keeps failing). Check *Last sync result*. |
| *Subscription manifest days remaining* – *Not supported* | No manifest imported in the organization. |
| *Get HTTPS certificate* – *Not supported* | The classic agent runs on Satellite instead of agent2, or the host has no agent interface. |
| *HTTPS certificate is invalid*, but the certificate is fine | The CA is missing from `/etc/pki/ca-trust` on the Satellite server (section 5). The error text is in the *HTTPS certificate validation message* item. |

Raw API responses (*Get …* items, tag `component: raw`) are kept for 1 h. *Latest data → History* shows exactly what Satellite returned.

---

## 12. Scope and limitations

- One organization is monitored (`{$SATELLITE.ORG.ID}`). Capsules are not monitored.
- Errata are counted as **installable** (available in the host's CV and lifecycle environment), like the *Installable* filter in *Content → Errata*.
- The Satellite operating system (systemd services, `/var/lib/pulp` disks, PostgreSQL) is monitored by a separate Linux template.
