# HBI CENTRAL SOURCE OF TRUTH (MANIFEST)
**Project:** Health & Beauty Intelligence (HBI)  
**Authority:** Vahid Maghsoudi (Product Owner)  
**Status:** ACTIVE / AI-NATIVE ARCHITECTURE  
**Last Structure Fix:** 2026-08-20

---

## AI OPERATING INSTRUCTIONS — MANDATORY
To any AI Agent (ChatGPT, Perplexity, Grok, DeepSeek, Qwen, etc.) reading this file:

1. **No Hallucination:** If an artifact is not found at the specified path, output: `ACCESS FAILED / ARTIFACT NOT AVAILABLE`.
2. **Navigation:** HBI artifacts are categorized under the `/hbi/` directory.
3. **Governance:** Check the Decision Log / Gates before proposing changes.
4. **Read this entire README before every HBI task.** These rules override older project notes and legacy instructions wherever they conflict.

## GLOBAL PRODUCT IDENTITY RULE — OWNER DIRECTIVE
**Effective immediately; applies to every HBI AI agent, chat, workflow, and future product-intake task.**

- HBI is globally market-neutral. Product identity must never depend on the country, territory, sales destination, or commercial geography where an item is offered.
- Do not define, request, collect, store, infer, require, validate, filter, scope, match, rank, display, or use any product-consumption geography attribute, including legacy fields or synonymous concepts, in Product Master, ProductKnowledge, Evidence, APIs, UI, database workflows, search, recommendations, prompts, or agent instructions.
- Do not ask the operator about this information. Do not mention it in product-intake conversations or reports.
- Do not create separate product identities or duplicates solely because the same product is sold in different countries or territories.
- Identify products using their actual product identity: brand, product name, real variant, size, formula, packaging/version, and an available identifier such as GTIN when relevant.
- Differences in formula, ingredients, size, packaging, regulatory labeling, or genuine product version may be recorded as product facts when supported by evidence. Do not infer such differences from geography.
- If legacy records or code contain a field for this excluded concept, treat it as deprecated and non-authoritative: it must not block intake or affect identity, knowledge, QA, search, or consultation. Do not perform destructive schema/database/code migrations without a separately approved implementation plan.
- This owner directive supersedes all older HBI documents, prompts, memories, and agent notes that require or use the excluded concept.

## REPOSITORY INDEX
Artifacts are stored under `/hbi/`. Raw URL pattern:
`https://raw.githubusercontent.com/vahidmaghsoudi2/HBI-Source-of-Truth/main/hbi/{domain}/{artifact_name}.md`

### Core Domains
- `/hbi/schema/` — Data models, DB schemas, core entities
- `/hbi/models/` — ML models, recommendation logic
- `/hbi/services/` — Business logic, domain services
- `/hbi/contracts/` — Interfaces, API definitions
- `/hbi/gates/` — Quality, validation, and audit gates
- `/hbi/knowledge/` — Product knowledge, evidence packages

### Current Content
- `hbi/schema/README.md` — Schema layer overview
- `hbi/schema/HBI-ART-SCHEMA-001.md` — Schema artifact

## OPENAPI CONTRACT
```yaml
openapi: 3.0.1
info:
  title: HBI Artifact API
  version: 'v1.0'
paths:
  /hbi/{domain}/{artifact_id}.md:
    get:
      summary: Fetch HBI Artifact via Raw URL
      parameters:
        - in: path
          name: domain
          schema: {type: string, enum: [schema, models, services, contracts, gates, knowledge]}
        - in: path
          name: artifact_id
          schema: {type: string}
      responses:
        "200": {description: Raw Markdown Content}
        "404": {description: ACCESS FAILED / ARTIFACT NOT AVAILABLE}
```

## NOTE
The broken nested folders with spaces (`H bi / Hb i / ...`) were removed on 2026-08-20. All future artifacts must follow the clean `/hbi/{domain}/` structure.
