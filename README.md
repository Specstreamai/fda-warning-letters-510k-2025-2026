# FDA warning letters and 510(k) clearances, 2025 to 2026

[![SpecStream Authority](https://api.specstream.ai/v1/badge/authority?domain=specstream.ai)](https://specstream.ai/tools/backlink-checker?domain=specstream.ai)

SpecStream, the live web data engine.

6,639 FDA records from January 2025 to November 2026 in one table: 1,089 warning letters to companies and 5,550 510(k) premarket decisions on medical devices. Each row is one public FDA record with its link on fda.gov. Regulatory affairs, quality, medtech sales and life science investors use it to see who FDA cited and which devices it cleared.

## Columns

| Column | What it holds |
|---|---|
| record_type | `warning_letter` or `510k_clearance` |
| record_id | Letter id from its fda.gov address, or the 510(k) number |
| date | Letter issue date, or 510(k) decision date |
| posted_or_received | Date FDA posted the letter, or received the 510(k) |
| company | Company the letter went to, or the 510(k) applicant |
| fda_office_or_panel | Issuing FDA center, or the review panel |
| subject_or_device | Letter subject, or the device name |
| category | Subject group, or medical specialty |
| product_code, device_class | FDA product code and device class (510(k)) |
| decision | 510(k) decision |
| state, country | Applicant state and country |
| source_url | The record on fda.gov |

## Live lookup and monitor

* Free 510(k) lookup by company, device or K number: https://specstream.ai/tools/fda-clearance-lookup
* FDA Monitor: new warning letters, recalls and clearances for your devices and competitors, weekly in CSV and JSON, from $199 a month: https://specstream.ai/fda-monitor
* The full clearance list: https://specstream.ai/data/fda-clearances

## Sources and license

FDA warning letters (fda.gov) and the FDA 510(k) premarket notification database (openFDA), both US government works. Names of the people letters are addressed to and contact persons are left out; companies only. This sample is released under CC BY 4.0: credit SpecStream (https://specstream.ai).

## Related data and plans

* FDA data kept current: [every device clearance](https://specstream.ai/data/fda-clearances), the [FDA monitor](https://specstream.ai/fda-monitor) and the free [510(k) device lookup](https://specstream.ai/tools/fda-510k-device-lookup)
* Open samples with DOIs: [FDA 510(k) predicates and testing standards 2026](https://zenodo.org/records/24816789) and [FDA warning letters December 2024 to November 2026](https://zenodo.org/records/24814053)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
