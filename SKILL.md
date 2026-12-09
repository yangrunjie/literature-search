---
name: literature-search
description: Search, verify, deduplicate, grade, classify, and export scholarly literature with DOI-level evidence, publisher and subject-database first searching, Chinese journal-site fallback, domestic/international grouping, BibTeX output, and a LaTeX catalog. Use when Codex is asked to find papers, build a bibliography, conduct a literature search or review, compare domestic and international research, verify references or DOIs, or export literature to BibTeX/LaTeX. By default, return more than 100 verified works, with at least 30% Chinese-language works and at least 30% published within the most recent five-year window; do not create Excel output unless explicitly requested.
---

# Literature Search

Build an auditable bibliography from real academic databases, publisher records, and journal records. Never infer or invent a title, author, venue, year, DOI, database record, or verification result.

## Apply defaults

- If the user gives no target count, deliver at least 101 eligible, deduplicated works. Search for 110-130 candidates so later exclusions do not break the quota.
- If the user explicitly requests a quick search, target 20-30 works. If the user requests a systematic or comprehensive search, preserve full queries, screening decisions, and exclusion reasons. Otherwise apply the 101-work standard mode.
- Require Chinese-language works to be at least `ceil(0.30 * N)` of the final set.
- Require recent works to be at least `ceil(0.30 * N)` of the final set. A work is recent when its publication date is no earlier than five calendar years before the search date. If only a year is known, count only years `current_year - 4` through `current_year` as recent.
- Allow Chinese-language and recent subsets to overlap. Report both counts independently.
- Treat a user-specified count or ratio as overriding only that default. Preserve all verification rules unless the user explicitly relaxes them.
- Interpret Chinese literature as Chinese-language scholarly work, not merely work by Chinese authors. Mark the language for every record.
- Distinguish `language`, `author/institution region`, and `study/deployment region`. English-language papers written by Chinese authors or Chinese institutions are not Chinese-language literature, but they may be evidence for domestic research capability or domestic development status. Do not use language alone to classify domestic versus international research in narrative reviews.
- Organize the final bibliography into separate domestic and international sections. Preserve one continuous reference-number sequence across both sections unless the user requests separate numbering.
- Classify region by verified affiliation first. When affiliation and explicit region metadata are unavailable, inspect all author and institution names: classify clearly Chinese Pinyin author names as domestic and clearly non-Chinese author or institution names as international. Record this as an author-name heuristic, not as verified affiliation evidence.

## Execute the search

1. Parse the topic into concepts, synonyms, abbreviations, related terms, and Chinese/English translations. Record inclusion and exclusion criteria before screening.
2. Read [references/source-verification.md](references/source-verification.md) and follow its source, DOI, and evidence rules.
3. Search multiple complementary sources. Prefer direct publisher, subject, and journal records for first-pass discovery because they expose titles, abstracts, DOI, venue, and article pages directly. For engineering, materials, NDT, ultrasonic, electronics, energy, and similar topics, search ScienceDirect, IEEE Xplore, SpringerLink, Wiley, MDPI, IOP, ASME, AIP/ASA, Elsevier journal pages, and other relevant publisher or society sites before treating Scopus or Web of Science as primary discovery. Use Google Scholar for broad discovery; Crossref, Semantic Scholar, and OpenAlex for metadata and citation expansion; arXiv for preprints. Use Scopus and Web of Science as curated indexing/citation expansion sources when accessible, not as mandatory first stops. Do not claim a source was searched if access, authentication, or subscription restrictions prevented a real query.
4. For Chinese-language coverage, search CNKI and Wanfang when accessible. If they are inaccessible, state that clearly and search accessible Chinese journal official sites, publisher platforms, and DOI pages instead. For mechanical, electrical, structural, vibration, impact, acoustic, ultrasonic, and NDT topics, include relevant journal sites such as 《机械工程学报》, 《中国机械工程》, 《中国电机工程学报》, 《电工技术学报》, 《工程力学》, 《爆炸与冲击》, 《振动与冲击》, 《声学学报》, 《应用声学》, 《无损检测》, and other topic-matched journal homepages. Do not describe journal-site or Crossref/OpenAlex records as CNKI/Wanfang search results.
5. Search in batches and maintain a candidate ledger containing query, source, retrieval date, record URL, title, authors, year/date, venue, language, document type, DOI, abstract source, volume, issue, pages, screening status, relevance grade, and quality grade.
6. Add ledger fields for corresponding-author country/region, institution country/region, region classification, classification basis, and confidence. Use affiliation metadata from publisher pages, Crossref/OpenAlex/Semantic Scholar, CNKI/Wanfang, or article full records when accessible. If no affiliation or explicit region is available, inspect author and institution names; assign clearly Chinese Pinyin names to the domestic group and clearly non-Chinese names to the international group. Mark these records with `region_basis=author_name_heuristic` and never present them as affiliation-verified.
7. Screen title and abstract against the stated criteria. Exclude irrelevant, duplicate, retracted, unverified, or DOI-less records from the main bibliography.
8. Normalize DOI values to lowercase bare form by removing `https://doi.org/`, `http://dx.doi.org/`, `doi:`, whitespace, and trailing punctuation. Deduplicate first by normalized DOI, then by normalized title plus first author and year. Merge preprint, conference, online-first, and final journal versions as one work unless the user needs version comparison; normally retain the final peer-reviewed version and record version relations.
9. Verify each retained item individually. Do not treat a search-result snippet, an AI-generated citation, or another paper's reference list as verification.
10. Recalculate quotas after every exclusion. Continue searching until the final eligible set, not the raw candidate set, satisfies all count and ratio requirements.

## Efficiency and reliability workflow

- Start with a 5-10 minute source access probe before large searches. Test whether ScienceDirect, IEEE Xplore, SpringerLink, Crossref, OpenAlex, CNKI, Wanfang, and key Chinese journal sites are reachable. Record inaccessible or rate-limited sources immediately.
- Use a staged candidate funnel. First gather high-signal candidates from publisher/journal pages and a small number of metadata queries. Then score titles/abstracts. Verify DOI and fetch abstracts only for candidates likely to enter the final set plus quota-critical backups.
- Avoid slow per-candidate DOI lookups for the whole raw pool. If a publisher, journal page, or Crossref search result already provides DOI metadata, treat it as first-pass DOI evidence and reserve DOI-resolution checks for retained or near-retained candidates.
- Cache query results, DOI metadata, and resolved URLs in a project-local ledger. Reuse cached verified records within the same task instead of re-querying Crossref/OpenAlex/DOI for every rerun.
- Keep source-specific batches small and visible. Emit progress after each query family and after every 20-30 DOI checks so stalls caused by rate limits or slow endpoints are obvious.
- If OpenAlex, Crossref, or another metadata API is rate-limited, switch to publisher/journal pages and DOI pages instead of waiting indefinitely. Do not let a single slow API block the whole bibliography.
- Build Chinese coverage from targeted journal/site searches when CNKI/Wanfang are unavailable. Use journal-specific queries and DOI pages, then label the discovery source as the journal site or DOI source, not as CNKI/Wanfang.
- Decide the output shape early. If the user wants a narrative review with ordinary numbered references, do not spend time generating a large in-document evidence table; keep audit details in the BibTeX, ledger, or appendix.

## Grade usefulness

- Assign relevance as `high`, `medium`, or `background` from the title, abstract, and inclusion criteria. Do not retain off-topic works to satisfy the target count.
- Assign evidence quality as `core`, `supplementary`, or `caution`. Consider peer-review status, publication type, venue, study design, sample size when relevant, methodological transparency, citation context, and correction/retraction signals.
- Keep these grades auditable and avoid equating citation count, Scopus indexing, or Web of Science indexing alone with scientific quality.

## Enforce DOI integrity

- Include a DOI in every main-list reference and render it as `https://doi.org/<doi>`.
- Confirm that the DOI resolves and that the resolved metadata matches the candidate title, first author or author group, venue, and publication year without material conflict.
- Prefer the DOI shown by the publisher and corroborate it with Crossref or another authoritative index. For arXiv records, use a verified journal/conference DOI; never convert an arXiv identifier into a DOI.
- Never construct a DOI from a publisher pattern. Never correct an unresolved DOI by guessing.
- If a relevant work has no DOI, place it in an optional "Excluded or DOI-unavailable candidates" appendix only when useful; do not count it toward `N` or either quota.

## Produce an auditable result

State the search date, databases and journal sites actually searched, exact queries or query families, date range, inclusion/exclusion criteria, and access limitations. Then provide:

1. A quota summary with final `N`, required and actual Chinese-language counts and percentages, and required and actual recent counts and percentages.
2. A deduplicated evidence table or audit appendix with sequential ID, full citation, language, publication date, normalized DOI link, discovery source, verification source(s), record URL, relevance grade, quality grade, version relation, and verification status. If the user requests a plain reference-list document, keep this audit data in a separate appendix or ledger rather than forcing a large table into the main narrative.
3. A formatted reference list in the user's requested style; otherwise use GB/T 7714 for Chinese-language requests and a consistent author-year style for other requests. Separate it into domestic and international sections, keep numbering continuous, and include every verified DOI link.
4. A concise exclusion summary covering duplicates, DOI failures, metadata conflicts, retractions, topic exclusions, and inaccessible databases.

## Export BibTeX and LaTeX

Read [references/bibtex-latex-output.md](references/bibtex-latex-output.md) and follow it exactly whenever literature is delivered. Create these two deliverables unless the user explicitly requests fewer:

- `literature_references.bib`: valid, deduplicated BibTeX records.
- `literature_catalog.tex`: a UTF-8 `ctex` document listing every work's metadata, DOI, verification sources, grades, and abstract or clearly labeled abstract summary, unless the user asks for a plain narrative document with references only at the end.

Do not create Excel, XLSX, CSV, or other spreadsheet deliverables unless the user explicitly requests that format. Put audit tables and literature details directly in the LaTeX document unless the user requests a plain reference-list format.

Use English filenames. Validate that the number of verified BibTeX entries equals the number of literature records in the LaTeX catalog and the reported final `N`.

Run `scripts/audit_literature_bib.py` in a project-specific Python virtual environment against the final `.bib` file. Pass user overrides through `--target-count`, `--chinese-ratio`, and `--recent-ratio`. Treat any reported missing field, duplicate DOI/key, invalid year, article volume/issue/pages gap, or quota failure as blocking until corrected.

Compile the `.tex` with XeLaTeX for validation. Deliver the PDF only when the user requests a PDF; otherwise deliver the `.bib` and `.tex` files.

Do not present a partially verified set as complete. If database access or topic scarcity makes a requirement impossible, report the verified partial count, identify the exact unmet quota, and explain the evidence gap instead of padding the bibliography.
