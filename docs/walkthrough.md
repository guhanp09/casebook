# Three saved investigations

Start with the recorded outputs. Each trace includes the query, source version, cutoff date, evidence and decision.

| Request | Saved decision | What to inspect |
| --- | --- | --- |
| Configure TLS verification with a custom certificate authority | Evidence found | The reply quotes tagged HTTPX SSL documentation and links to a related issue. Follow the tagged source and check the version. |
| Repair a cracked concrete foundation | Insufficient evidence | The evidence list is empty. The reply asks for diagnostic information, exposing a generic fallback that could be more specific about the supported domain. |
| Configure SSL with HTTPX 0.28.1 as of 1 December 2024 | Insufficient evidence | The version/date filter excludes documents published after the requested cutoff. |

[Open the complete structured traces](../reports/investigation_examples.json) · [See the application preview](investigation.png)

The benchmark uses 78 authored questions. Its development and test sets use different wording around overlapping themes. The tests show where retrieval and source checks worked on this scope. Citation integrity checks exact excerpts and source provenance. Whether advice fits a real incident requires reviewing the evidence and the environment. [Methodology and results](../reports/analysis.md)
