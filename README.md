# ByteShield Threat Intelligence Feed

Aggregated threat intelligence for ByteShield devices.

## Files

- `threat_domains.json` - Full threat domain list (JSON array)
- `threat_domains.json.gz` - Compressed version
- `manifest.json` - Metadata (hash, timestamp, domain count)

## Format

```json
[
  {
    "domain": "evil-example.com",
    "category": "malware|phishing|c2",
    "severity": "critical|high|medium|low",
    "source": "urlhaus|openphish|certpl",
    "last_seen": "2025-03-28T..."
  }
]
```

## Sources

- **OpenPhish** - Phishing URLs (https://openphish.com)
- **URLhaus** - Malware URLs (https://urlhaus.abuse.ch)
- **CERT.PL** - Polish CERT malware domains (https://cert.pl)

## Update Frequency

Updated 2-3 times per week.

## Usage

ByteShield devices sync from this feed via `bs_threat_sync.py`.

```bash
# Device sync client checks manifest hash, downloads if changed
python /opt/byte-shield/scripts/bs_threat_sync.py
```

## License

Feed data is sourced from public threat intelligence feeds.
See individual source licenses for terms.
