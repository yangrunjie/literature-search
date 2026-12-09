# Source and verification policy

## Source roles

Use at least three complementary source families when available:

- Broad discovery: Google Scholar.
- Publisher and subject records: ScienceDirect, IEEE Xplore, SpringerLink, Wiley, MDPI, IOP, ASME, AIP/ASA, Elsevier journal pages, and other topic-matched publisher or society sites.
- Curated citation indexes: Scopus when accessible; Web of Science only when accessible or explicitly requested.
- Metadata and citation indexes: Crossref, Semantic Scholar, OpenAlex.
- Subject repositories: arXiv and other field-appropriate repositories.
- Chinese academic databases: CNKI and Wanfang when accessible.
- Chinese journal official sites and publisher platforms when CNKI/Wanfang are inaccessible.

For engineering, materials, ultrasonic, NDT, electrical, mechanical, energy, and similar topics, use ScienceDirect and other publisher/subject records as first-pass discovery sources before Scopus or Web of Science. Treat Scopus and Web of Science as curated indexing and citation expansion sources, not as proof that a work exists or that all metadata are correct.

For a Chinese-language quota, search CNKI and Wanfang when accessible. If either is inaccessible, state that limitation and search accessible Chinese journal official sites, publisher pages, DOI pages, Crossref, OpenAlex, or other authoritative records. Do not describe journal-site, Crossref, OpenAlex, or DOI-resolution records as CNKI/Wanfang search results.

Language is not the same as domestic/international origin. English-language papers may be authored by Chinese researchers or Chinese institutions, and Chinese-language papers may discuss international work. Classify domestic versus international evidence using this order: verified author affiliation or corresponding-author region; explicit institution, project, deployment, or study region; author/institution-name heuristic. When affiliation and explicit region are unavailable, treat clearly Chinese Pinyin author names as domestic and clearly non-Chinese author or institution names as international. Record `region_basis=author_name_heuristic` and a low or medium confidence value. Use this heuristic for bibliography grouping and descriptive counts only; do not call it verified affiliation or use it alone for strong country-specific capability claims.

For Chinese engineering and NDT topics, consider official journal sites and publisher platforms for journals such as:

- 《机械工程学报》
- 《中国机械工程》
- 《中国电机工程学报》
- 《电工技术学报》
- 《工程力学》
- 《爆炸与冲击》
- 《振动与冲击》
- 《声学学报》
- 《应用声学》
- 《无损检测》
- other topic-matched Chinese journal homepages.

## Minimum evidence for each retained work

Retain a work only when all checks pass:

1. Open a real record in at least one approved academic, publisher, subject, journal, DOI, or metadata source.
2. Obtain DOI metadata from a publisher page, DOI resolution, Crossref, or an authoritative database record.
3. Resolve `https://doi.org/<doi>` successfully.
4. Match title, author identity, venue, and year/date across the discovery record and DOI evidence. Accept harmless differences in punctuation, transliteration, online-first versus issue year, or abbreviated venue names; flag material conflicts.
5. Check for retraction or withdrawal notices on the publisher record and, when available, Crossref metadata.

For domestic/international analysis, also record author affiliation country/region or corresponding-author country/region when visible. If unavailable, record the author-name heuristic decision, basis, and confidence separately. Verified affiliation remains required before making strong country/region-specific claims from that work.

Prefer two independent evidence points: one discovery/index/journal record and one publisher/DOI metadata record. A publisher page and DOI resolution to that same page count as one evidence family, so corroborate with Crossref, OpenAlex, Semantic Scholar, CNKI, Wanfang, a journal official site, or another authoritative index when possible.

## Approved-domain guidance

Recognize legitimate regional or product domains used by the named services, but verify branding and destination before relying on them. Typical official hosts include:

- `scholar.google.com`
- `scopus.com`, `www.scopus.com`
- `webofscience.com`, `clarivate.com`
- `api.crossref.org`, `search.crossref.org`, `doi.org`
- `semanticscholar.org`
- `openalex.org`
- `arxiv.org`
- `ieeexplore.ieee.org`
- `sciencedirect.com`
- `link.springer.com`
- `onlinelibrary.wiley.com`
- `mdpi.com`
- `iopscience.iop.org`
- `asmedigitalcollection.asme.org`
- `pubs.aip.org`
- `asa.scitation.org`
- `cnki.net`
- `wanfangdata.com.cn`

For Chinese journal official sites, verify that the site is the journal, society, publisher, university, institute, or recognized hosting platform before relying on it. Record the journal-site URL in the candidate ledger.

Do not use ResearchGate, Academia.edu, blogs, commercial bibliography pages, generic web search snippets, or AI answers as the sole evidence for a retained record. They may suggest candidates only.

Use Web of Science only as an optional supplement. Record its accession number when available. If Web of Science is inaccessible, proceed with accessible publisher, subject, metadata, journal, and Scopus sources and state that Web of Science was not searched.

## Access and speed triage

Before running a large search, classify sources as:

- `fast-accessible`: search and records load without login, captcha, or long delay.
- `accessible-slow`: records load but requests are slow; use smaller batches and cache results.
- `metadata-only`: source can verify DOI/metadata but is weak for discovery.
- `login-required`: source cannot be searched in the current session; state the limitation and do not claim it was searched.
- `rate-limited`: pause, reduce request volume, or switch to publisher/journal pages.

Use this triage to choose the route. For example, if OpenAlex search is rate-limited but ScienceDirect and publisher pages work, continue with publisher discovery plus Crossref verification. If CNKI and Wanfang require login, use Chinese journal official sites and DOI pages, and record that CNKI/Wanfang were not searched.

For slow APIs, verify retained and near-retained candidates only. Do not spend time resolving DOI metadata for hundreds of low-score raw candidates when the final target is 100-200 works.

## Record decisions

Use one of these statuses in the candidate ledger:

- `verified`: all eligibility and DOI checks pass.
- `duplicate`: DOI or work-level duplicate.
- `off-topic`: fails stated inclusion criteria.
- `doi-missing`: no DOI can be verified.
- `doi-unresolved`: supplied DOI does not resolve.
- `metadata-conflict`: DOI metadata materially disagrees with the candidate.
- `retracted-or-withdrawn`: authoritative notice found.
- `access-unverified`: access barriers prevent required checks.

Only `verified` records enter the main bibliography or quota calculations.
