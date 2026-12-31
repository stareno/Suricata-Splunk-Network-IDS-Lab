# Validation
All tests used the isolated host-only lab. ICMP: 25 requests and replies, five alerts. HTTP: temporary Python server on port 8080, benign query marker `/?marker=../`, HTTP 200, one alert. TCP: five SYN burst alerts to port 8080; exact generator command not retained. All 11 events were allowed.

## Manual correlation (UTC)
- 13:29:22–23: ICMP alerts.
- 13:31:29: HTTP access log and EVE alert agree on source, URI, response status and second-level timestamp.
- 13:33:20: TCP SYN burst alerts.

## Limitations
No distinct-port scan proof, exploitation, IPS blocking, automated cross-source correlation, formal negative test suite or sustained performance benchmark. Temporary HTTP server cleanup was not verified. Wazuh-specific steps were not performed. Original full YAML and Splunk configuration files were not supplied. Tune against normal traffic, verify log rotation and field extraction, monitor resource usage, and use mirrored traffic for broader visibility.
