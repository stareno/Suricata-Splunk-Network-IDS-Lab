# Troubleshooting
| Symptom | Evidence / resolution |
|---|---|
| Service failed | eth0 absent; corrected to enp0s3 and populated rules file. |
| Signature parser error | Removed rejected unique_on dst_port option; revised SID 1001001 to rev 2. |
| Splunk cannot read EVE | Targeted directory and file ACL; read test succeeded. |
| Inflated counts 80/16/80 | 11 events each showed two SID values after generic spath; explicit aliases yielded 5/1/5. Duplicate extraction is likely, not independently proven. |
| Resource constraints | Both services active with 852 MiB available RAM and 557 MiB swap used at one instant; not a benchmark. |
