# US Adult Day Care Healthcare Clinics v2 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Medtech and Healthcare Organizations v2 Directory** (7,416,679 total rows across US medtech and healthcare provider lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Adult Day Care Healthcare Clinics v2"
```

## Sample Schema

Columns: `name`, `identifier`, `record_type`, `specialty_or_cat`, `group_or_mfr`, `city`, `state_or_safety`, `tier_label`, `year`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-medtech-healthcare-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
