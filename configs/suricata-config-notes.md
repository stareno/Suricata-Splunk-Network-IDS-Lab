# Configuration excerpts
Merge into the existing YAML; do not replace the full file. Back up first. Adapt the interface and subnet to your own lab.
```yaml
HOME_NET: "[192.168.56.0/24]" # under vars.address-groups
af-packet:
  - interface: enp0s3
default-rule-path: /var/lib/suricata/rules
rule-files:
  - /etc/suricata/rules/local.rules
  - suricata.rules
```
Enable fast and eve-log outputs in the existing outputs section. Validate with `sudo suricata -T -c /etc/suricata/suricata.yaml --init-errors-fatal` before restarting. This is an excerpt, not a standalone configuration.
