# Wazuh Home Lab (SOC Tier 1)

Personal SOC Tier 1 home lab built on Ubuntu (VMware) to practice log monitoring, alert review, and basic SIEM workflows alongside Splunk. Initial setup and troubleshooting were assisted by AI.

## Scope & Honest Notes
- **Role focus:** SOC Tier 1 operations (agent status, alert triage, basic SPL queries).
- **Lab setup:** Built with AI assistance; heavy services were run sequentially when needed to keep the VM responsive.
- **Excluded files:** Installation archives (`wazuh-install-files.tar`, `wazuh-install.sh`, Docker bundles), VM disk files, raw packet captures, and the unredacted copy of the Wazuh Discover screenshot are excluded via `.gitignore`.
- **Sanitization note:** The internal lab IP address in the Wazuh Discover screenshot has been redacted in `screenshots/Screenshot 2026-12-27 at 02-07-17 Discover - Wazuh (redacted).png` and replaced with `<REDACTED_LAB_IP>`. Review any future artifacts for internal IPs, credentials, or host paths before publishing.

## Architecture & Data Flow
```text
Ubuntu Endpoint / Agent (Splunk-server12233)
        │
        ├──▶ Wazuh Manager / Dashboard (wazuh-alerts-*)
        └──▶ Splunk Enterprise (index=wazuh_alerts)
```

## What Was Practiced
- Reviewing Wazuh alerts indexed in Splunk (`index=wazuh_alerts`), including `rootcheck` anomaly events, `Apparmor DENIED`, `PAM: Login session opened.`, and CIS/SCA benchmark checks.
- Testing authentication/brute-force keyword queries against `index=wazuh_alerts` (confirming no failed-auth or brute-force alerts were present in the captured window).
- Cross-checking alert counts, severity levels, and agent connectivity across Splunk and the Wazuh Discover/Overview views.

## Technical Triage Notes
- **Duplicate events in Splunk:** Both normalized table screenshots (`18-18-22` and `18-18-34`) show identical rows repeated twice with the exact same millisecond timestamp, and 13 of 17 rule types in the all-time `stats` breakdown (`18-23-34`) have even counts (e.g., `rootcheck`: 112, `Apparmor DENIED`: 28, `Wazuh server started.`: 6, `dpkg`: 6). This indicates likely duplicate ingestion into `index=wazuh_alerts` and helps explain why Splunk reports 81 events (24h) while Wazuh Overview reports 52 alerts (24h).
- **Wazuh rule 510 (`rootcheck`) on `/usr/bin/md5sum`:** In the Discover screenshot, rule `510` (level `7`, `rule.firedtimes: 28`) flags `/usr/bin/md5sum` with `Trojaned version of file detected.` On modern Ubuntu/Linux systems, this is a common `rootcheck` false positive (typically caused by expected distribution binary/signature differences rather than actual compromise) and should be validated against package integrity (`dpkg -V`) before escalation.
- **SCA OS mismatch:** The all-time Splunk breakdown includes `CIS Benchmark for Amazon Linux 2023 Benchmark v1.0.0.` rules (e.g., `Score less than 80% (52)`) even though the lab endpoint is documented as Ubuntu. The SCA policy mapping or imported benchmark should be checked if policy compliance reporting is used.
- **Agent status at capture time:** The Wazuh Overview screenshot shows `0 Active / 1 Disconnected` agent, consistent with running heavy VM services sequentially to conserve resources.

## Sample SPL Queries
See [`queries.spl`](queries.spl) for the full, commented set of queries used in the screenshots:

```spl
index=wazuh_alerts | spath | eval level=coalesce('rule.level', rule.level), desc=coalesce('rule.description', rule.description), agent=coalesce('agent.name', agent.name) | table _time, level, desc, agent | sort - _time
```

```spl
index=wazuh_alerts ("authentication" OR "failed" OR "brute" OR "sshd" OR "invalid user")
| stats count by rule.description agent.name
| sort - count
```

```spl
index=wazuh_alerts
| stats count by rule.level rule.description
| sort - count
```

## Repository Structure
```text
WAZUH-SOC_HomeLAB/
├── README.md
├── .gitignore
├── queries.spl
└── screenshots/
    ├── Screenshot 2026-12-26 at 18-18-22 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-18-34 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-21-09 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-26 at 18-23-34 Search Splunk 9.4.1.png
    ├── Screenshot 2026-12-27 at 02-07-17 Discover - Wazuh (redacted).png
    └── Screenshot 2026-12-27 at 02-42-43 Wazuh.png
```

## Screenshots & SPL Evidence
- [`screenshots/Screenshot 2026-12-26 at 18-18-22 Search Splunk 9.4.1.png`](screenshots/Screenshot%202026-12-26%20at%2018-18-22%20Search%20Splunk%209.4.1.png) — `index=wazuh_alerts` with `spath`/`coalesce` table view (81 events in last 24h, mostly `rootcheck` level 7 on `Splunk-server12233`; page 1 of 5, duplicate timestamps visible).
- [`screenshots/Screenshot 2026-12-26 at 18-18-34 Search Splunk 9.4.1.png`](screenshots/Screenshot%202026-12-26%20at%2018-18-34%20Search%20Splunk%209.4.1.png) — Same `spath`/`coalesce` SPL query (page 5 of 5) showing duplicated `Wazuh agent started.` (level 3).
- [`screenshots/Screenshot 2026-12-26 at 18-21-09 Search Splunk 9.4.1.png`](screenshots/Screenshot%202026-12-26%20at%2018-21-09%20Search%20Splunk%209.4.1.png) — Auth/brute-force SPL filter (`"authentication" OR "failed" OR "brute" OR "sshd" OR "invalid user"`) returning 4 events (`Apparmor DENIED`: 2, `PAM: Login session opened.`: 2).
- [`screenshots/Screenshot 2026-12-26 at 18-23-34 Search Splunk 9.4.1.png`](screenshots/Screenshot%202026-12-26%20at%2018-23-34%20Search%20Splunk%209.4.1.png) — All-time breakdown by `rule.level` and `rule.description` (186 events across 17 rule types).
- [`screenshots/Screenshot 2026-12-27 at 02-07-17 Discover - Wazuh (redacted).png`](screenshots/Screenshot%202026-12-27%20at%2002-07-17%20Discover%20-%20Wazuh%20%28redacted%29.png) — Sanitized Wazuh Discover view (`wazuh-alerts-*`, `rule.level: 7 to 11`, 28 hits, showing `rootcheck` rule `510` / `/usr/bin/md5sum` alert; `agent.ip` redacted).
- [`screenshots/Screenshot 2026-12-27 at 02-42-43 Wazuh.png`](screenshots/Screenshot%202026-12-27%20at%2002-42-43%20Wazuh.png) — Wazuh Overview dashboard (0 active / 1 disconnected agent; 28 medium, 24 low alerts in last 24h).
