# Prompts and reference inputs

The Spanish prompt builders preserve the source templates. Each run inserts study text or findings and the applicable catalog at runtime.

| Stage | Template | Reference input |
| --- | --- | --- |
| Full-text eligibility | [Screening and consolidation](01_full_text_screening.md) | [HODDC role taxonomy](hoddc_roles.json) |
| Finding extraction and task assignment | [O*NET extraction](02_extraction_onet.md) | [O*NET task catalog](onet_task_catalog.csv). The builder includes the task code, English text, and Spanish gloss. |
| SWEBOK classification and blinded comparison | [SWEBOK mapping](03_swebok_mapping.md) | [Knowledge areas](swebok_area_catalog.csv) and [boundary rules](swebok_boundary_rules.csv). For the blinded comparison the same builder is called with the proposed assignment withheld. |
