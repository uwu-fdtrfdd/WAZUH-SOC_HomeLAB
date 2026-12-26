<div align="center">

<img src="screenshots/wazuh-soc-homelab-banner.png" alt="WAZUH-SOC_HomeLAB Banner" width="100%" />

<h1>🛡️ WAZUH-SOC_HomeLAB</h1>

<p><strong>SOC Tier 1 home lab: Wazuh + Splunk Enterprise, SPL triage, and sanitized lab notes</strong></p>

<p>
  <img src="https://img.shields.io/badge/Role-SOC%20Tier%201-0F766E?style=flat-square" alt="Role: SOC Tier 1" />
  <img src="https://img.shields.io/badge/EDR%2FXDR-Wazuh-00A9E0?style=flat-square" alt="EDR/XDR: Wazuh" />
  <img src="https://img.shields.io/badge/SIEM-Splunk%20Enterprise%209.4.1-65A637?style=flat-square" alt="SIEM: Splunk Enterprise 9.4.1" />
  <img src="https://img.shields.io/badge/Runtime-Docker-2496ED?style=flat-square" alt="Runtime: Docker" />
  <img src="https://img.shields.io/badge/OS-Ubuntu%20%2F%20VMware-E95420?style=flat-square" alt="OS: Ubuntu / VMware" />
  <img src="https://img.shields.io/badge/Repo-Sanitized%20Lab-1D4ED8?style=flat-square" alt="Repo: Sanitized Lab" />
</p>

<p>
  <a href="#end-to-end-architecture--data-flow">Architecture</a> ·
  <a href="#step-by-step-build--integration-guide">Build Guide</a> ·
  <a href="#spl-queries--investigation-breakdown">SPL Queries</a> ·
  <a href="#triage-findings--lab-quirks">Triage Findings</a> ·
  <a href="#comprehensive-troubleshooting-playbook">Troubleshooting</a> ·
  <a href="#screenshots-gallery">Screenshots</a> ·
  <a href="#repo-hygiene">Repo Hygiene</a>
</p>

</div>

---

## Executive Summary & Scope

This repository documents a personal **SOC Tier 1 home lab** built on **Ubuntu (VMware)** to practice alert triage, agent health checks, and SIEM workflows across **Wazuh** (Dockerized lab setup) and **Splunk Enterprise 9.4.1**.

> **Honest framing:** Initial setup and troubleshooting were **AI-assisted**. Because heavy SIEM/XDR services share a single VM, services were run **sequentially** when needed to stay responsive. This repo intentionally excludes installers, VM disks, packet captures, and raw unredacted artifacts — it is a sanitized portfolio writeup focused on SOC Tier 1 operations and evidence-based triage.

---

## End-to-End Architecture & Data Flow

```text
+--------------------------------------------+
|  Monitored Host / Endpoint                 |
|  Agent: Splunk-server12233 (agent.id: 001) |
|  IP:    <REDACTED_LAB_IP>                  |
+----------------------+---------------------+
                       |
                       v
+--------------------------------------------+
|  Wazuh (Docker / Manager: wazuh.manager)   |
|  • Native rules, rootcheck, SCA, AppArmor  |
|  • Dashboard index pattern: wazuh-alerts-* |
+----------------------+---------------------+
                       |
          +------------+------------+
          |                         |
          v                         v
+-------------------+     +-----------------------+
| Wazuh Dashboard   |     | Splunk Enterprise     |
| Discover/Overview |     | v9.4.1                |
| (wazuh-alerts-*)  |     | (index=wazuh_alerts)  |
+-------------------+     +-----------+-----------+
                                      |
                                      v
                          +-----------------------+
                          | SPL Search & Triage   |
                          | • spath / coalesce    |
                          | • Keyword hunting     |
                          | • Rule/level stats    |
                          +-----------------------+
```

### Component & Repo Hygiene Table

| Component / Artifact | Identifier / Status | Notes |
| :--- | :--- | :--- |
| **Monitored Endpoint / Agent** | `Splunk-server12233` (`agent.id: 001`) | Ubuntu VMware host generating `rootcheck`, `AppArmor`, `PAM`, `dpkg`, `systemd`, and `SCA` telemetry. |
| **Wazuh Manager & Dashboard** | `wazuh.manager` / `wazuh-alerts-*` | Primary alert engine and Discover/Overview interface. |
| **Splunk Enterprise** | v9.4.1 / `index=wazuh_alerts` | Secondary SIEM used for SPL normalization, keyword checks, and all-time rule aggregations. |
| **Heavy / Excluded Artifacts** | Ignored via [`.gitignore`](.gitignore) | `wazuh-install-files.tar`, `wazuh-install.sh`, Docker bundles, VM disks/snapshots, `.pcap`/`.pcapng`, logs/secrets, and the unredacted Discover screenshot. |
| **Sanitized Evidence** | Tracked under `screenshots/` | Redacted Discover copy replaces internal lab IP with `<REDACTED_LAB_IP>`. |

---

## Step-by-Step Build & Integration Guide

> Any example Docker or Splunk commands below are clearly tagged **`[Template / Verify for your environment]`** — they are reference commands for reproducing the workflow, not logs of automated scripts committed to this repo.

### Step 1 — Ubuntu VMware Baseline & Resource Planning

- Start with a clean Ubuntu VM in VMware Workstation/Player.
- Because running **Wazuh (Indexer + Manager + Dashboard)** together with **Splunk Enterprise** is RAM- and CPU-intensive on a single VM, run heavy stacks **sequentially** when triaging or capturing screenshots so the host stays responsive.
- Record lab IPs, credentials, and host paths locally — **never commit them** to Git.

### Step 2 — Docker & Wazuh Inside Docker

- Install Docker Engine and the Docker Compose plugin, then deploy the official Wazuh Docker stack (single-node is lightest for a SOC Tier 1 lab).
- **Initial setup note:** Deployment and container troubleshooting were AI-assisted; heavy Docker bundles and install scripts (`wazuh-install-files.tar`, `wazuh-install.sh`) are intentionally excluded via [`.gitignore`](.gitignore).

```bash
# [Template / Verify for your environment]
# Check container lifecycle and resource usage
docker compose ps
docker stats --no-stream

# Inspect manager/indexer/dashboard health or startup issues
docker compose logs --tail=100 wazuh.manager
```

- Wait for the Wazuh Indexer, Manager, and Dashboard containers to report healthy before opening the Dashboard and checking **Agents Summary** and **Discover** (`wazuh-alerts-*`).

### Step 3 — Integrating Wazuh Alerts with Splunk Enterprise

- Forward or ingest Wazuh JSON alert logs (e.g., `alerts.json` from the manager) into a dedicated Splunk index named **`wazuh_alerts`** using your preferred Splunk input/forwarder setup.
- Verify events are searchable in Splunk with `index=wazuh_alerts`, and normalize nested JSON keys using `spath` + `coalesce`:

```spl
index=wazuh_alerts | spath | eval level=coalesce('rule.level', rule.level), desc=coalesce('rule.description', rule.description), agent=coalesce('agent.name', agent.name) | table _time, level, desc, agent | sort - _time
```

- Cross-check time windows and alert counts between **Splunk (`index=wazuh_alerts`)** and **Wazuh Discover (`wazuh-alerts-*`)** to catch ingestion gaps or duplicates early (see [Triage Findings](#triage-findings--lab-quirks)).

```bash
# [Template / Verify for your environment]
# Confirm Splunk service health when running sequentially on the VM
sudo /opt/splunk/bin/splunk status
```

### Step 4 — SPL Investigation Workflow

- Keep reproducible queries in [`queries.spl`](queries.spl) with comments recording the screenshot, time window, and observed event count.
- See the [SPL Queries & Investigation Breakdown](#spl-queries--investigation-breakdown) section below for all 3 exact queries used in this lab.

### Step 5 — Sanitization, Redaction & Git/GitHub Packaging

1. **Organize files:** Keep documentation in `README.md`, SPL queries in `queries.spl`, exclusions in `.gitignore`, and approved images in `screenshots/`.
2. **Redact sensitive artifacts:** Replace any visible private IP (such as `agent.ip` in the Wazuh Discover screenshot) with `<REDACTED_LAB_IP>` in a **separate copy** (`(redacted).png`) and ignore the original via `.gitignore`.
3. **Verify before committing:** Confirm all Markdown links and HTML `<img>` paths resolve on disk and run a regex check ensuring zero private lab IPs appear in tracked text files.
4. **Git workflow (`main` branch, no force-push):**
   - `git init -b main`
   - `git check-ignore -v "screenshots/Screenshot 2026-12-27 at 02-07-17 Discover - Wazuh.png"`
   - `git add . && git commit -m "docs: add sanitized SOC Tier 1 Wazuh-Splunk home lab writeup"`
   - `git remote add origin https://github.com/uwu-fdtrfdd/WAZUH-SOC_HomeLAB.git`
   - `git push -u origin main`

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

Real anomalies captured in the screenshots — documented as a SOC Tier 1 analyst would flag them during review:

| Finding | Evidence Seen | Tier 1 Triage Interpretation |
| :--- | :--- | :--- |
| **Duplicate events in Splunk** | Doubled rows with identical timestamps in `18-18-22` and `18-18-34`; **13 of 17** rule types in `18-23-34` have even counts (`112`, `28`, `6`, `6`, `6`, `4`, `4`, `4`, `4`, `2`, `2`, `2`, `2`). | Indicates likely duplicate ingestion into `index=wazuh_alerts`. Needs forwarder/input deduplication review before trusting alert volume metrics or building dashboards. |
| **Wazuh rule `510` (`rootcheck`) on `/usr/bin/md5sum`** | Discover view shows `rule.id: 510`, `rule.level: 7`, `rule.firedtimes: 28`, `data.file: /usr/bin/md5sum`, `data.title: Trojaned version of file detected.`. | Common `rootcheck` false positive on modern Ubuntu/Linux systems due to expected distribution binary/signature differences. Verify package integrity (e.g., `dpkg -V`) before escalating. |
| **SCA rule OS mismatch** | All-time Splunk table lists `CIS Benchmark for Amazon Linux 2023 Benchmark v1.0.0.` (including `Score less than 80% (52)`) even though the host is documented as Ubuntu. | Policy/benchmark mismatch in the SCA profile mapping. Audit which benchmark is assigned before using compliance scores for reporting. |
| **Agent status &amp; count comparison** | Wazuh Overview: **0 Active / 1 Disconnected**, **52 alerts / 24h** (`0` Critical, `0` High, `28` Medium, `24` Low). Splunk 24h table: **81 events / 24h**. | Disconnected state reflects sequential VM service operation to save resources. The `81` vs. `52` gap aligns with different capture windows and duplicate ingestion in Splunk. |

---

## Comprehensive Troubleshooting Playbook

### 1. Docker & Wazuh Container Issues

| Symptom | Likely Cause | Check / Mitigation |
| :--- | :--- | :--- |
| **VM freezes or containers get killed (OOM)** | Running Wazuh stack + Splunk Enterprise simultaneously exceeds VM memory. | Run heavy stacks **sequentially**, stop unused containers, and monitor via `docker stats --no-stream` `[Template / Verify for your environment]`. |
| **Agent shows `Disconnected` in Overview (`0 Active / 1 Disconnected`)** | Agent service stopped, manager container not running, or sequential shutdown during capture. | Confirm manager/agent services are running and check container logs (`docker compose logs --tail=100 wazuh.manager`) `[Template / Verify for your environment]`. |
| **Rule `510` (`rootcheck`) floods level `7` alerts** | Known false positive on modern Linux binaries (e.g., `/usr/bin/md5sum`). | Validate binary integrity locally (`dpkg -V`) before escalating or tuning rule noise. |

### 2. Wazuh ↔ Splunk Enterprise Ingestion Issues

| Symptom | Likely Cause | Check / Mitigation |
| :--- | :--- | :--- |
| **Duplicate rows / doubled counts in Splunk** | Multiple inputs monitoring the same `alerts.json`, or re-indexed data during restarts. | Verify timestamps in table view (as seen in `18-18-22` / `18-18-34`) and audit Splunk inputs/forwarder checkpoints. |
| **Nested fields missing or empty in table view** | JSON field names differ (`rule.level` vs. quoted `'rule.level'`). | Use `spath` + `coalesce('rule.level', rule.level)` as shown in [`queries.spl`](queries.spl). |
| **Splunk count (`81` / 24h) ≠ Wazuh count (`52` / 24h)** | Mismatched search time windows and/or duplicate Splunk ingestion. | Always align exact UTC/local time bounds on both platforms before comparing totals. |

### 3. Git, GitHub & Packaging Issues

| Issue Encountered | Root Cause | Exact Fix Used |
| :--- | :--- | :--- |
| **`git` not found in PowerShell `PATH`** | Git for Windows was not installed yet. | Installed via `winget install --id Git.Git -e --source winget` (v2.56.1.2) and refreshed `PATH`. |
| **Broken Markdown link for `(redacted).png`** | Unescaped parentheses inside `[label](url)` break CommonMark/GitHub parsing at the first `)`. | URL-encoded parentheses as `%28redacted%29` and verified all links resolve on disk. |
| **IP redaction without Python/Pillow** | Python was not installed on the Windows host. | Used built-in PowerShell + `.NET System.Drawing` to measure pixel coordinates and mask both `agent.ip` values with `<REDACTED_LAB_IP>` in a separate `(redacted).png` copy. |
| **Browser / CDN image rendering delay** | Newly pushed PNGs on GitHub can briefly lag or cache right after push. | Wait a moment and hard-refresh; verify URL-encoded paths (`%20`, `%28`, `%29`) match filenames exactly. |
| **Antigravity transient `HTTP 503` errors** | Temporary upstream capacity/availability spikes during multi-step sessions. | Retry the request cleanly without re-initializing Git or force-pushing; confirm `git status` before continuing. |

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

## Repo Hygiene

```text
WAZUH-SOC_HomeLAB/
├── .gitignore
├── README.md
├── queries.spl
└── screenshots/
    ├── wazuh-soc-homelab-banner.png
    ├── Screenshot 2026-12-26 at 18-18-22 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-18-34 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-21-09 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-23-34 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-27 at 02-07-17 Discover - Wazuh (redacted).png
    └── Screenshot 2026-12-27 at 02-42-43 Wazuh.png
```

- **No secrets / no force-push:** Repository history contains only sanitized documentation, SPL queries, `.gitignore`, banner, and approved screenshots.
- **Privacy check:** Verified via `git check-ignore -v` that the unredacted Discover screenshot is ignored and never staged.
