<p align="center">
  <img src="repository-assets/banner.png" alt="National Civics Catalog" width="1000">
</p>

# National Civics Catalog

Civic Atlas maintains this directory of U.S. public meeting sources. Find where a state, county, city or township posts meeting calendars, agendas, minutes, notices or recordings. Each identified source belongs to the public body or a service it authorizes.

For example, the [Oregon file](states/or.jsonl) points to [Portland’s council agenda index](https://www.portland.gov/council/agenda/all). The catalog gives you the route to that index and the evidence for it. The city hosts the documents.

## Get the data

[Browse state and territory files](https://github.com/TheCivicAtlas/national-civics-catalog/tree/main/states) or [download the full directory](https://huggingface.co/datasets/CivicAtlas/national-civics-catalog/resolve/main/data/national.jsonl) (33.7 MB). Both layouts contain the same records. Each line is one JSON object.

To use one state, download its file into your working directory. This example prints the meeting source and last check for Portland, Oregon.

```python
import json
from pathlib import Path

for line in Path("or.jsonl").read_text(encoding="utf-8").splitlines():
    record = json.loads(line)
    if record["public_body_name"] == "Portland" and record["public_body_type"] == "municipality":
        print(record["meeting_source_url"], record["meeting_source_last_checked_date"])
```

## Coverage and last checks

Total locations checked: 38,707.

- 🟢 21,319 identified meeting endpoints
- 🟢 20,086 reviewed
- 🟡 1,233 awaiting review
- 🔴 17,388 locations without an identified meeting endpoint

> 17,388 records are marked `needs_source`. The roster includes these governments even though no qualifying source was identified. They may still hold meetings and publish records.

Of the 20,086 reviewed entries, 20,000 were marked working, 75 blocked and 11 empty. The latest review covered 12 records on December 29, 2026. Other source checks date to August 2026. Check the date on each record before relying on it. Several governments can share a meeting portal.

The starting roster uses the Census Bureau’s 2022 Government Units Listing. Coverage of Tribal governments, special districts, unincorporated communities and newer governments is incomplete. Read the [methodology](methodology/README.md) for the selection and review process.

## Read a record

Use `catalog_record_id` to track a record across updates. Files are sorted by this ID. A record spanning several states appears under its alphabetically first state code. Use `state_codes` and `coverage` for the full area.

- `meeting_source_url` points to a recurring source. A null value means the catalog has no source for that entry.
- `meeting_source_evidence_url` gives the evidence connecting a source to the public body. `roster_source_url` documents the roster entry when available.
- `meeting_source_status` and `meeting_source_last_checked_date` describe the last recorded observation. A source marked `unverified` awaits review.

See the [record schema](schema.json) and [v1 to v2 field mapping](MIGRATING_V1_TO_V2.md).

## Suggest a correction

[Report a problem or suggest a source](https://github.com/TheCivicAtlas/national-civics-catalog/issues/new/choose). Include the public body, location and an official page that supports the change. See [how to contribute](CONTRIBUTING.md).

## Reuse

Catalog data, schema, metadata and documentation are available under [CC0 1.0 Universal](LICENSE). You can use them for personal, public or commercial projects without attribution. Check the terms of each source before reusing meeting materials. See [NOTICE](NOTICE) and [third-party notices](THIRD_PARTY_NOTICES.md).

