# Installation and integration
On Ubuntu Server, the lab used the OISF stable PPA and Emerging Threats Open rules. Reproduction commands (adapt to your environment):
```bash
sudo add-apt-repository ppa:oisf/suricata-stable
sudo apt update
sudo apt install suricata jq acl
sudo suricata-update
ip -br -4 addr
sudo cp -a /etc/suricata/suricata.yaml /etc/suricata/suricata.yaml.backup
sudo install -D -m 644 configs/local.rules /etc/suricata/rules/local.rules
```
Merge the documented YAML excerpts manually, then:
```bash
sudo suricata -T -c /etc/suricata/suricata.yaml --init-errors-fatal
sudo systemctl reset-failed suricata
sudo systemctl restart suricata
systemctl is-active suricata
sudo tail -n 12 /var/log/suricata/suricata.log
```
With Splunk Enterprise already installed at /opt/splunk and its service account configured:
```bash
sudo setfacl -m u:splunk:rx /var/log/suricata
sudo setfacl -m u:splunk:r /var/log/suricata/eve.json
sudo -u splunk test -r /var/log/suricata/eve.json
sudo -u splunk /opt/splunk/bin/splunk start
sudo -u splunk /opt/splunk/bin/splunk add monitor /var/log/suricata/eve.json -index main -sourcetype suricata:eve
```
Authenticate interactively. Verify ingestion with the supplied SPL. Review ACL persistence after rotation and enable appropriate TLS in production.
