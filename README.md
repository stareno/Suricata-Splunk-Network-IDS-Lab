# Suricata + Splunk Network IDS Lab

**Moataz Mostafa Ali Ibrahim | CYBERSTER Blue Team Internship — Week 03 (Tasks 01–02)**

A hands-on detection engineering project executed on 31 December 2026 in an isolated VirtualBox host-only network. Suricata 8.0.9 runs in passive IDS mode and Splunk Enterprise 10.9.0.3 indexes its EVE JSON output.

## Architecture
```mermaid
flowchart LR
 A[Ubuntu host: 192.168.56.1] --> B[Ubuntu Server VM: 192.168.56.10]
 B --> C[Suricata AF_PACKET: enp0s3]
 C --> D[EVE JSON]
 D --> E[Splunk main index]
 E --> F[SPL investigation]
```
VM: 2 GB allocated RAM, 2 GiB swap. Visibility is limited to observed VM traffic.

## Validated results
| SID | Detection | Alerts |
|---|---|---:|
| 1001001 | TCP SYN burst | 5 |
| 1001002 | HTTP traversal-pattern marker | 1 |
| 1001003 | ICMP echo burst | 5 |
| | **Total** | **11** |

All actions were allowed. 53,865 rules loaded successfully, with zero failures or skips. No exploitation or blocking is claimed.

![Validated Splunk results](screenshots/23-corrected-counts.png)

## Engineering highlights
- Corrected an invalid capture interface and missing rules.
- Developed three custom signatures and fixed a parser incompatibility.
- Granted targeted ACL permissions to the Splunk service account.
- Resolved inflated SPL aggregation using explicit JSON field extraction.
- Manually correlated an HTTP access log with an EVE alert.

## Project files
- [Installation and integration](docs/installation.md)
- [Custom rules](configs/local.rules)
- [Configuration notes](configs/suricata-config-notes.md)
- [SPL searches](searches/splunk-detection-searches.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Validation and limitations](docs/detection-validation.md)
- [Full technical report](reports/Week_03_SIEM_Engineering_Report.pdf)
- [Evidence index](screenshots/README.md)

## Scope and responsible use
Splunk substitutes for Wazuh due to hardware constraints; Wazuh-specific steps were not performed. This covers Tasks 01–02, not all outline tasks. Use only systems you own or are authorized to test. Configuration snippets are reconstructed from evidence, not original full configuration exports.

## References
- [Suricata documentation](https://docs.suricata.io/)
- [Splunk documentation](https://help.splunk.com/)
