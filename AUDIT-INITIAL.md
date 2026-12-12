# Itqan preliminary audit

Date: 2026-12-12
Repository: `mahmoud401271/mudarrisak`
Baseline commit: `1f75b4631720173ff9a94ef78e968eb85cfeb672`
Audit branch: `itqan-development`

## Scope and limitation

This is a read-only preliminary review of the public repository. The five `demo-*.html` files embed demonstration question data. The production `app-*.html` files obtain licensed content at runtime from the activation/data service, so the demo datasets are not proof that every production question has been reviewed. No application code or production deployment was changed.

## Demonstration dataset inventory

| File | Questions | Units | Lessons | Fill-in questions | True/false questions |
|---|---:|---:|---:|---:|---:|
| demo-g5-8.html | 6,288 | 114 | 575 | 157 | 3,950 |
| demo-g9.html | 1,069 | 65 | 229 | 77 | 660 |
| demo-g10.html | 1,828 | 51 | 170 | 34 | 1,196 |
| demo-g11.html | 2,763 | 54 | 246 | 84 | 1,764 |
| demo-g12.html | 1,204 | 55 | 232 | 13 | 792 |
| **Total** | **13,152** | **339** | **1,452** | **365** | **8,362** |

## Initial findings

1. **Arabic fill-answer normalization is broad.** The `normA` function removes diacritics and tatweel, normalizes several Arabic letters, maps taa marbuta to haa, removes the definite article from words longer than three characters, and removes spaces. This may be useful for accepting common typing variants, but it should be tested for false-positive matches (different answers accidentally treated as equal) as well as false negatives.
2. **Fill-in questions use a distinct data shape.** In the demo data, fill questions carry a `fill` accepted-answer list and render as a text field; the extra empty entries in the four-slot `a` array are therefore not, by themselves, defective multiple-choice options.
3. **Repeated question stems need context-aware review.** Exact repeated stems appear in the demo data. Some are intentional because the accompanying figure or answer choices differ; others may be deliberate practice variants. They should not be automatically deleted as duplicates.
4. **Production question data is not fully present in the public app source.** The full app calls its activation/data service to retrieve content. A complete content-accuracy audit therefore needs an authorized export of the live question bank or its source materials; activation secrets should not be shared in chat.
5. **Curriculum accuracy cannot be certified from code structure alone.** Each question, answer key, explanation, and grade/subject alignment must be checked against the relevant Omani textbook or official curriculum source.

## Recommended next steps

1. Obtain a safe export of the production question bank (CSV/JSON) without student records, activation codes, or secrets.
2. Obtain the relevant Omani textbook/source files or official curriculum references by grade and subject.
3. Build automated checks for missing answers, invalid answer keys, malformed fill entries, duplicate stems with differing keys, ambiguous normalized answers, and numeric/calculation questions.
4. Review flagged items with subject-specific human verification before changing the live bank.

## Safety

The branch `itqan-development` was created from the baseline commit. No production branch, app file, database, or Cloudflare deployment was modified.
