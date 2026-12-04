# EDUCON 2027 supplementary material

This supplement documents how the study selected literature on generative AI and professional software work, extracted reported changes, and mapped those changes to O*NET tasks and SWEBOK knowledge areas.

## Contents

| Item | Contents |
| --- | --- |
| [Methodology](METHODOLOGY.md) | Search, selection, scope filter, extraction, mapping, verification, and limitations |
| [Included studies](included_studies/primary_studies.csv) | 42 studies with stable IDs, DOI, and retrieval provenance |
| [Search filters](search/cluster_queries.csv) | OpenAlex queries for the nine eligible HODDC clusters |
| [Prompts](prompts/README.md) | Source prompt templates and reference catalogs |
| [Results](results/onet_swebok_formato.csv) | 613 findings and the [primary O*NET × SWEBOK cross-tabulation](results/onet_swebok.csv) |

## Study in brief

The analysis includes 42 studies and 613 findings from nine original HODDC cluster searches. From the historical corpus of 61 studies and 824 findings, the scope filter removed Technology Delivery Management and studies retrieved exclusively through the complementary SFIA skill search. Three studies retrieved through both routes qualified through their HODDC cluster provenance.

O*NET assignments cover 521 findings, with 92 outside the 17 tasks. SWEBOK assignments cover 576 findings, with 28 outside the knowledge-area definitions and 9 with insufficient context. The finding-level CSV preserves primary and secondary codes. The cross-tabulation uses primary codes and counts distinct studies within each cell.

Join the study index and finding table by `study_id`. IDs beginning with `P` come from the general-search dataset. IDs beginning with `W` are OpenAlex work IDs. Use `finding_id` to refer to an individual finding. The findings table provides the source section and page where available. The study index records DOI, publication links, and original retrieval provenance.
