<div align="center">

<h1>🛡️ WAZUH-SOC_HomeLAB</h1>

<p><strong>Personal SOC Tier 1 Home Lab — Alert Triage, SPL Investigations &amp; Cross-SIEM Verification with Wazuh and Splunk Enterprise</strong></p>

<p>
  <img src="https://img.shields.io/badge/Role-SOC%20Tier%201-0F766E?style=flat-square" alt="Role: SOC Tier 1" />
  <img src="https://img.shields.io/badge/SIEM-Splunk%20Enterprise%209.4.1-65A637?style=flat-square" alt="SIEM: Splunk Enterprise 9.4.1" />
  <img src="https://img.shields.io/badge/EDR%2FXDR-Wazuh-00A9E0?style=flat-square" alt="EDR/XDR: Wazuh" />
  <img src="https://img.shields.io/badge/OS-Ubuntu%20%2F%20VMware-E95420?style=flat-square" alt="OS: Ubuntu / VMware" />
  <img src="https://img.shields.io/badge/Privacy-Sanitized-1D4ED8?style=flat-square" alt="Privacy: Sanitized" />
</p>

<p>
  <a href="#architecture--ingestion-flow">Architecture</a> ·
  <a href="#spl-queries--investigation-breakdown">SPL Queries</a> ·
  <a href="#triage-findings--lab-quirks">Triage Findings</a> ·
  <a href="#screenshots-gallery">Screenshots</a> ·
  <a href="#repo-hygiene">Repo Hygiene</a>
</p>

</div>

---

## Executive Summary & Scope

This repository documents a personal **SOC Tier 1 home lab** built on Ubuntu (VMware) to practice everyday alert triage, agent health verification, and basic SIEM searching across **Wazuh** and **Splunk Enterprise 9.4.1**.

| Area | Details |
| :--- | :--- |
| **Role focus** | SOC Tier 1 operations — reviewing alert volume/severity, checking agent connectivity, validating false positives, and running structured SPL queries. |
| **Build honesty** | Initial lab installation and troubleshooting were **AI-assisted**. Heavy services were run **sequentially** when needed to keep the VM responsive. |
| **Excluded artifacts** | VM disk images/snapshots, packet captures (`.pcap`/`.pcapng`), install archives (`wazuh-install-files.tar`, `wazuh-install.sh`, Docker bundles), logs/secrets, and the unredacted Discover screenshot are excluded via [`.gitignore`](.gitignore). |
| **Sanitization** | Both occurrences of the internal lab IP address in the Wazuh Discover screenshot were replaced with `<REDACTED_LAB_IP>` in a separate copy (`(redacted).png`). The literal IP is omitted from tracked documentation and code. |

---

## Architecture & Ingestion Flow

```text
+------------------------------------------+
|  Ubuntu Endpoint / Agent                 |
|  Host: Splunk-server12233 (agent.id 001) |
|  IP:   <REDACTED_LAB_IP>                 |
+--------------------+---------------------+
                     |
          +----------+----------+
          |                     |
          v                     v
+-------------------+   +-------------------+
| Wazuh Manager     |   | Splunk Enterprise |
| (wazuh.manager)   |   | (v9.4.1)          |
| Index pattern:    |   | Index:            |
| wazuh-alerts-*    |   | index=wazuh_alerts|
+-------------------+   +-------------------+
```

| Component | Identifier / Index | Purpose in Lab |
| :--- | :--- | :--- |
| **Endpoint / Agent** | `Splunk-server12233` (`agent.id: 001`) | Generates host-based telemetry (`rootcheck`, `AppArmor`, `PAM`, `dpkg`, `systemd`, `SCA`). |
| **Wazuh Manager & Dashboard** | `wazuh.manager` / `wazuh-alerts-*` | Native alert ingestion, Discover filtering (`rule.level: 7 to 11`), and Overview severity/agent health monitoring. |
| **Splunk Enterprise 9.4.1** | `index=wazuh_alerts` | Secondary SIEM view for SPL field normalization (`spath`/`coalesce`), keyword hunting, and all-time rule aggregation. |

---

## Step-by-Step Lab Workflow

1. **Provision Lab VM & Stack:** Deployed Ubuntu on VMware with Wazuh and Splunk Enterprise 9.4.1 (AI-assisted setup; services run sequentially to stay within VM resources).
2. **Verify Alert Ingestion:** Confirmed alerts from `Splunk-server12233` landed in both Wazuh (`wazuh-alerts-*`) and Splunk (`index=wazuh_alerts`).
3. **Run Splunk SPL Triage Queries:**
   - Normalized nested JSON fields (`rule.level`, `rule.description`, `agent.name`) into a sortable table view (`18-18-22`, `18-18-34`).
   - Tested authentication/brute-force keyword filtering (`18-21-09`).
   - Aggregated all-time alert counts by `rule.level` and `rule.description` (`18-23-34`).
4. **Cross-Check in Wazuh Dashboard:**
   - Inspected high-volume level `7` alerts in **Discover** (`rule.level: 7 to 11`, `28` hits).
   - Checked **Overview** for 24-hour alert severity distribution and agent connectivity.
5. **Sanitize & Package for GitHub:**
   - Renamed the writeup to `README.md`, organized images under `screenshots/`, added [`.gitignore`](.gitignore) and [`queries.spl`](queries.spl).
   - Redacted `<REDACTED_LAB_IP>` in a sanitized copy of the Discover screenshot while keeping the unredacted original ignored locally.
   - Initialized Git (`main`), verified `.gitignore` and Markdown links, committed cleanly, and pushed without force-push.

---

## SPL Queries & Investigation Breakdown

All queries below are stored verbatim (with inline context comments) in [`queries.spl`](queries.spl).

| # | Purpose | Time Window | Result | Screenshot Evidence |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Normalized alert table (`spath` + `coalesce`) | Last 24h (`12/25/26 6:00 PM` – `12/26/26 6:17:30 PM`) | **81 events** (5 pages) | `18-18-22` (p.1), `18-18-34` (p.5) |
| **2** | Auth & brute-force keyword filter | Last 24h (`12/25/26 6:00 PM` – `12/26/26 6:20:59 PM`) | **4 events** (`Apparmor DENIED`: 2, `PAM: Login session opened.`: 2) | `18-21-09` |
| **3** | All-time breakdown by level & description | All time (before `12/26/26 6:23:12 PM`) | **186 events** across **17 rule types** | `18-23-34` |

<details>
<summary><strong>Query 1 — Normalized Alert Table View (Recent Activity / Triage)</strong></summary>

```spl
index=wazuh_alerts | spath | eval level=coalesce('rule.level', rule.level), desc=coalesce('rule.description', rule.description), agent=coalesce('agent.name', agent.name) | table _time, level, desc, agent | sort - _time
```

- **Observation:** Page 1 shows level `7` `Host-based anomaly detection event (rootcheck).` entries; page 5 shows level `3` `Wazuh agent started.`. Every row appears **twice** with identical millisecond timestamps.

</details>

<details>
<summary><strong>Query 2 — Authentication &amp; Brute-Force Keyword Check</strong></summary>

```spl
index=wazuh_alerts ("authentication" OR "failed" OR "brute" OR "sshd" OR "invalid user")
| stats count by rule.description agent.name
| sort - count
```

- **Observation:** Returned only `Apparmor DENIED` (2) and `PAM: Login session opened.` (2) on `Splunk-server12233`. No failed-authentication or brute-force alerts were observed in the captured window.

</details>

<details>
<summary><strong>Query 3 — All-Time Alert Breakdown by Severity Level &amp; Rule Description</strong></summary>

```spl
index=wazuh_alerts
| stats count by rule.level rule.description
| sort - count
```

- **Observation:** Top rules include `Host-based anomaly detection event (rootcheck).` (level 7, **112**), `Apparmor DENIED` (level 3, **28**), `Wazuh server started.` (level 3, **6**), `Dpkg (Debian Package) half configured.` (level 7, **6**), and `New dpkg (Debian Package) installed.` (level 7, **6**).

</details>

---

## Triage Findings & Lab Quirks

These real observations from the captured data reflect what a SOC Tier 1 analyst would flag during review rather than dismissing blindly:

| Finding | Evidence Seen | Tier 1 Triage Interpretation |
| :--- | :--- | :--- |
| **Duplicate events in Splunk** | Doubled rows with identical timestamps in `18-18-22` and `18-18-34`; **13 of 17** rule types in `18-23-34` have even counts (`112`, `28`, `6`, `6`, `6`, `4`, `4`, `4`, `4`, `2`, `2`, `2`, `2`). | Indicates likely duplicate ingestion into `index=wazuh_alerts`. Needs forwarder/input deduplication review before trusting alert volume metrics or building dashboards. |
| **Wazuh rule `510` (`rootcheck`) on `/usr/bin/md5sum`** | Discover view shows `rule.id: 510`, `rule.level: 7`, `rule.firedtimes: 28`, `data.file: /usr/bin/md5sum`, `data.title: Trojaned version of file detected.`. | Common `rootcheck` false positive on modern Ubuntu/Linux distributions due to expected binary/signature differences. Verify package integrity (e.g., `dpkg -V`) before escalating. |
| **SCA rule OS mismatch** | All-time Splunk table lists `CIS Benchmark for Amazon Linux 2023 Benchmark v1.0.0.` (including `Score less than 80% (52)`) even though the host is documented as Ubuntu. | Policy/benchmark mismatch in the SCA configuration. Worth auditing which SCA profile is attached before using compliance scores for reporting. |
| **Agent status &amp; count comparison** | Wazuh Overview: **0 Active / 1 Disconnected**, **52 alerts / 24h** (`0` Critical, `0` High, `28` Medium, `24` Low). Splunk 24h table: **81 events / 24h**. | Disconnected state reflects sequential VM service operation to save resources. The `81` vs. `52` gap aligns with different capture windows and duplicate ingestion in Splunk. |

---

## Screenshots Gallery

| Evidence | Preview &amp; Summary |
| :--- | :--- |
| **Splunk — Normalized Alert Table (p.1/5)** | <img src="screenshots/Screenshot%202026-12-26%20at%2018-18-22%20Search%20Splunk%209.4.1.png" width="520" alt="Splunk normalized alert table page 1" /><br />[`Screenshot 2026-12-26 at 18-18-22 Search Splunk 9.4.1.png`](screenshots/Screenshot%202026-12-26%20at%2018-18-22%20Search%20Splunk%209.4.1.png)<br />`index=wazuh_alerts` (`81` events, last 24h) — level `7` `rootcheck` alerts showing duplicated timestamps. |
| **Splunk — Normalized Alert Table (p.5/5)** | <img src="screenshots/Screenshot%202026-12-26%20at%2018-18-34%20Search%20Splunk%209.4.1.png" width="520" alt="Splunk normalized alert table page 5" /><br />[`Screenshot 2026-12-26 at 18-18-34 Search Splunk 9.4.1.png`](screenshots/Screenshot%202026-12-26%20at%2018-18-34%20Search%20Splunk%209.4.1.png)<br />Same query/window (page 5 of 5) — duplicated `Wazuh agent started.` (level `3`). |
| **Splunk — Auth / Brute-Force Filter** | <img src="screenshots/Screenshot%202026-12-26%20at%2018-21-09%20Search%20Splunk%209.4.1.png" width="520" alt="Splunk auth and brute-force keyword filter" /><br />[`Screenshot 2026-12-26 at 18-21-09 Search Splunk 9.4.1.png`](screenshots/Screenshot%202026-12-26%20at%2018-21-09%20Search%20Splunk%209.4.1.png)<br />Keyword search returning `4` events (`Apparmor DENIED`: 2, `PAM: Login session opened.`: 2); no brute-force alerts found. |
| **Splunk — All-Time Rule Breakdown** | <img src="screenshots/Screenshot%202026-12-26%20at%2018-23-34%20Search%20Splunk%209.4.1.png" width="520" alt="Splunk all-time rule breakdown" /><br />[`Screenshot 2026-12-26 at 18-23-34 Search Splunk 9.4.1.png`](screenshots/Screenshot%202026-12-26%20at%2018-23-34%20Search%20Splunk%209.4.1.png)<br />All-time `stats count` (`186` events across `17` rule types), highlighting `rootcheck` (`112`) and `Amazon Linux 2023` SCA rules. |
| **Wazuh — Discover (Sanitized)** | <img src="screenshots/Screenshot%202026-12-27%20at%2002-07-17%20Discover%20-%20Wazuh%20%28redacted%29.png" width="520" alt="Wazuh Discover sanitized screenshot" /><br />[`Screenshot 2026-12-27 at 02-07-17 Discover - Wazuh (redacted).png`](screenshots/Screenshot%202026-12-27%20at%2002-07-17%20Discover%20-%20Wazuh%20%28redacted%29.png)<br />`wazuh-alerts-*` (`rule.level: 7 to 11`, `28` hits) — rule `510` on `/usr/bin/md5sum` with `agent.ip` replaced by `<REDACTED_LAB_IP>`. |
| **Wazuh — Overview Dashboard** | <img src="screenshots/Screenshot%202026-12-27%20at%2002-42-43%20Wazuh.png" width="520" alt="Wazuh Overview dashboard" /><br />[`Screenshot 2026-12-27 at 02-42-43 Wazuh.png`](screenshots/Screenshot%202026-12-27%20at%2002-42-43%20Wazuh.png)<br />Agents Summary: `0` Active / `1` Disconnected. Last 24h: `0` Critical, `0` High, `28` Medium, `24` Low (`52` total). |

---

## Troubleshooting & Lessons Learned

- **Git not installed / missing from `PATH`:** Installed Git for Windows via `winget install --id Git.Git -e --source winget` (v2.56.1.2) and refreshed `PATH` before initializing the `main` branch and committing.
- **Unescaped parentheses in Markdown links:** Linking to `...(redacted).png` broke CommonMark/GitHub link parsing at the first `)`. Fixed by URL-encoding parentheses as `%28redacted%29` and running an automated link-existence check against disk.
- **Safe IP redaction without overwriting originals:** With Python/Pillow unavailable, used built-in Windows PowerShell + `.NET System.Drawing` to measure exact pixel bounds and mask both `agent.ip` entries with `<REDACTED_LAB_IP>` into a separate `(redacted).png` file, while excluding the original file via `.gitignore`.
- **Browser / CDN image rendering delay:** Newly pushed screenshots on GitHub can occasionally take a short moment to propagate or require a hard refresh after initial push; confirming raw file paths with URL-encoded spaces and parentheses prevents permanent broken previews.

---

## Repo Hygiene

```text
WAZUH-SOC_HomeLAB/
├── .gitignore
├── README.md
├── queries.spl
└── screenshots/
    ├── Screenshot 2026-12-26 at 18-18-22 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-18-34 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-21-09 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-23-34 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-27 at 02-07-17 Discover - Wazuh (redacted).png
    └── Screenshot 2026-12-27 at 02-42-43 Wazuh.png
```

- **No secrets / no force-push:** Repository history contains only the sanitized documentation, SPL queries, `.gitignore`, and approved screenshots.
- **Privacy check:** Verified via `git check-ignore -v` that the unredacted Discover screenshot is ignored and never staged.
