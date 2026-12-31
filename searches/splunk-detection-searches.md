# SPL searches

Use All time for reproducing the historical lab results.

## Corrected aggregation
```spl
index=main sourcetype="suricata:eve" "CYBERSTER LAB"
| spath input=_raw path=alert.signature_id output=rule_id
| spath input=_raw path=alert.signature output=rule_name
| spath input=_raw path=src_ip output=source_ip
| spath input=_raw path=dest_ip output=destination_ip
| stats count by rule_id rule_name source_ip destination_ip
```

## Timeline
```spl
index=main sourcetype="suricata:eve" "CYBERSTER LAB"
| spath input=_raw path=alert.signature_id output=rule_id
| spath input=_raw path=alert.signature output=rule_name
| spath input=_raw path=src_ip output=source_ip
| spath input=_raw path=dest_ip output=destination_ip
| spath path=timestamp output=event_timestamp
| spath path=alert.action output=action
| sort 0 event_timestamp
| table event_timestamp rule_id rule_name source_ip destination_ip action
```

## Diagnostic (not a final metric)
```spl
index=main sourcetype="suricata:eve" "CYBERSTER LAB"
| spath
| eval json_lines=mvcount(split(_raw,"\n"))
| eval sid_count=mvcount('alert.signature_id')
| stats count by json_lines sid_count
```
