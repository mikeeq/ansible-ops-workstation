# openwrt_isp_probe

Lightweight ISP quality probe for an OpenWrt router, built for the Xiaomi
AX3200 / Redmi AX6S (RB01, MT7622): 256 MB RAM, ~83 MB free flash, no USB.
Docker, InfluxDB and Grafana do not fit there, so the probe uses:

| Component | Size | Role |
|---|---|---|
| VictoriaMetrics single binary | 26 MB (compressed by UBIFS), ~25 MB RAM | time series DB (90 days) + web UI (vmui) with a built-in dashboard |
| `/usr/bin/isp-probe` (ash) | 15 KB | collector, runs as procd service |
| Ookla `speedtest` | 2.5 MB | full speed test |
| `fping`, `curl`, `coreutils-timeout` | small | packages from apk |

## What is measured

| Metric | Interval | Notes |
|---|---|---|
| `ping_*{target,kind}` | 1 ping/s, summarised every 60 s | loss, rtt min/avg/max, jitter, longest loss streak; `kind=gateway` is the ISP router |
| `connectivity_outage_s` | 60 s | seconds in the minute when **no** internet target answered |
| `http_*{host}` | 60 s | HTTPS check: ok, dns/connect/tls/ttfb/total ms |
| `dns_*{server}` | 60 s | lookup through the DNS servers received on WAN (10 ms resolution) |
| `wan_*` | 60 s | carrier, up, uptime, rx/tx bytes, errors |
| `lan_*_bytes` | 60 s | traffic forwarded between WAN and devices connected to the probe (LAN ports / its Wi-Fi), nftables counters in `/etc/nftables.d/90-isp-probe.nft`; dashboard shows LAN devices vs the probe itself (speedtest). Devices on the ISP router are not visible. Needs fw4 flow offloading off |
| `probe_*` | 60 s | router uptime (reboots / power cuts), RAM, free flash, temperature |
| `speedtest_*` | 5 min | down/up Mb/s, ping, jitter, latency under load, packet loss, % of contract, `below_usual`, `below_min`, `lan_down/up_mbps` (household traffic during the test); contract, usually available and minimum speeds as reference lines |

Evidence for the ISP, in `/root/isp-probe/`:

- `events.log` - human readable anomalies: `INTERNET OUTAGE`, `PACKET LOSS`,
  `LOCAL GATEWAY LOSS`, `HTTP/DNS FAILED`, `BELOW USUALLY AVAILABLE SPEED`,
  `BELOW MINIMUM SPEED`,
  `SPEEDTEST FAILED`, `PUBLIC IP CHANGED`, `WAN UP/DOWN`, `PROBE STARTED/STOPPED`
  (`STARTED` without a preceding `STOPPED` = power cut)
- `speedtest/YYYY-MM.csv` - every speed test with its speedtest.net result URL
  (older months gzipped)

The router has no RTC; nothing is recorded until ntpd has synced the clock.
A failed speed test is stored as 0 Mb/s and counts as below both thresholds.

Graphs connect consecutive measurements: VictoriaMetrics runs with
`-search.setLookbackToStep` and continuous panels use `interpolate()`, so a
gap only shows where no sample exists at all (bridged in vmui; Grafana
bridges gaps up to 10 minutes).

## Usage

```bash
# fresh OpenWrt (25.12+, apk) with internet on WAN
ansible-playbook -i inventory/hosts.yaml playbooks/isp-probe-openwrt.yaml \
  -l openwrt_ax3200_parents -k
```

At the parents': plug the probe WAN port into a LAN port of the ISP router.
Wi-Fi does not matter, the probe measures over the cable.

- Dashboard: `http://<probe>:8428/vmui/` -> **Dashboards** (from the parents'
  network use the probe WAN IP shown in the ISP router DHCP list, or the
  probe LAN `192.168.14.1`)
- On the router: `isp-probe status`, `isp-probe export 30d /tmp/isp.csv`
- Per-day contract compliance for a complaint: `isp-probe report 30` (CSV,
  calendar days in local time)

## Contract compliance

Polish ISPs declare three speeds (e.g. TK Chopin price list): **maximum** -
reached at least once a day, **usually available** (75% of max) - for 80% of
the day, **minimum** (50% of max) - at any time. The dashboard row
"Zgodność z umową" and `isp-probe report` check exactly that, separately for
download and upload, using the share of 5-minute tests as the share of the
day. `report` marks a day `compliant=NO` when any of the three fails; failed
tests count as below both thresholds (see the `failed` column).
- Optional Grafana on a PC: `playbooks/isp-probe-grafana.yaml`
  (`-e isp_probe_grafana_vm_url=http://<probe>:8428`)

## Complaint generator (reklamacja)

`isp-probe-complaint` (Python, ~8 s and ~45 MB RAM for a full month on the
AX3200) builds a printable HTML complaint for a calendar month or a date range:

- letter laid out like the ISP complaint form (customer data, period, subject,
  justification with per-criterion day counts, expected contractual penalty
  `bad days x 1/30 x average monthly bill`, payout, reply channel), plus a
  request for a measurement with the ISP's own method (EU 2015/2120 art. 4(4))
- appendix: summary, daily download/upload charts with the thresholds, median
  speed by hour of day, outage minutes per day, day-by-day verdicts, outage
  episodes (with ONT reachable or not), worst tests with speedtest.net links,
  methodology
- a failed speed test counts as 0 Mb/s only if the probe saw the internet
  down at that time; other failures (e.g. Ookla server errors) are ignored
- a day is judged only with >= 50% measurement coverage and >= 24 tests

```bash
isp-probe-complaint                    # current month so far (cron: daily 06:10)
isp-probe-complaint --previous-month   # cron: 1st of the month 06:20
isp-probe-complaint --from 2026-12-01 --to 2026-12-15
```

Reports (and per-day CSV) are in `/root/isp-probe/reports`, served by a
separate reports-only uhttpd instance: `http://<probe>:8081/`. Print to PDF from
the browser, fill in the yellow blanks, sign and send.

ISP and package details come from `openwrt_isp_probe_complaint`; personal data
from `openwrt_isp_probe_customer`, which belongs in the private inventory:

```yaml
# ../ansible-ops-private/inventory/... host vars of openwrt_ax3200_parents
openwrt_isp_probe_customer:
  customer_name: "..."
  customer_city: "..."
  customer_address: "..."
  service_address: "..."
  customer_id: "..."        # numer ewidencyjny
  customer_phone: "..."
  customer_email: "..."
  bank_account: "..."       # only with payout: bank
```

## Flash and RAM budget (AX3200, measured)

| Item | Flash |
|---|---|
| OpenWrt overlay total | 88 MB |
| python3 for Ansible, packages | ~14 MB |
| VictoriaMetrics + speedtest binaries | ~28 MB raw (UBIFS compresses) |
| free after install | ~60 MB |
| metrics, 90 days (simulated 9.4 M samples, ~270 KB/day) | ~25 MB, up to ~33 MB (+1 month until the oldest monthly partition is dropped) + merge headroom |
| speedtest CSV | ~1.8 MB current month + ~0.6 MB per gzipped month (6 kept) |
| event log | 2 MB + 5 rotated gz files |

Retention and safety nets:

- VictoriaMetrics `-retentionPeriod=90d` deletes old data automatically
- VictoriaMetrics turns read-only below 8 MiB free (`openwrt_isp_probe_vm_min_free_disk`)
- CSV kept for `openwrt_isp_probe_csv_keep_months`, event logs for `openwrt_isp_probe_event_log_keep` rotations
- below `openwrt_isp_probe_low_disk_kb` (12 MB) free the oldest archives are deleted (`LOW FLASH SPACE` event)
- unsent metrics are buffered in RAM, capped at 8 MB

Raising the retention to ~120d still fits; above that the margin gets thin.
RAM: VictoriaMetrics uses ~40-60 MB RSS (GOMEMLIMIT=48MiB, query result cache
off, 1 MiB index caches), leaving ~95 MB available for the complaint generator.

## Notes

- A speed test every 5 minutes on a 150 Mb/s line moves roughly 250 MB per
  test (~70 GB/day) and saturates the link for ~20 s. Raise
  `openwrt_isp_probe_speedtest_interval` on metered links.
- Flash budget after install: ~59 MB free; 90 days of metrics take a few MB.
  VictoriaMetrics goes read-only below `openwrt_isp_probe_vm_min_free_disk`.
- `openwrt_isp_probe_wan_vmui` / `openwrt_isp_probe_wan_ssh` open ports 8428
  and 22 from the WAN side (the parents' home network).
- `files/dashboard-vmui.json` and `isp_probe_grafana/files/isp-probe.json`
  share the same panels; keep them in sync when changing metrics.
