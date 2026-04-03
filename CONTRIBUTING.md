# Contributing

Thank you for helping maintain this formula reference. Accuracy is the top priority — coaches and athletes rely on these formulas for training prescription and performance tracking.

---

## Types of Contributions Welcome

### Formula Corrections

If you find a formula that produces incorrect results compared to its published source:

1. Open an Issue with the title: `Formula error: [section name]`
2. Provide:
   - The incorrect formula as currently written
   - The correct version with primary source citation (journal article, textbook, or official standard)
   - A worked numerical example showing the discrepancy

### New Content

Additions are welcome if they:
- Come from peer-reviewed literature (journals, textbooks, official federation standards)
- Address a gap in the current coverage (e.g., a missing formula category, a new validated method)
- Follow the existing format (formula, source, worked example)

### Table Updates

Standards tables (strength norms, FFMI references) may need updates when:
- A new large-scale validation study revises existing benchmarks
- A sports federation updates official coefficients (e.g., IPF DOTS update)

---

## Accuracy Standard

All formula claims must cite at least one:
- Peer-reviewed journal article (PubMed-indexed preferred)
- Published textbook from a recognised exercise science body (ACSM, NSCA, IPF)
- Official federation technical document

If your contribution contradicts an existing source, explain the discrepancy in the PR description.

---

## Code Contributions

Scripts are reference implementations — documentation first, code second.

- Produce correct results matching the canonical formula
- Be readable and well-commented
- Require no dependencies beyond Python's standard library

---

## What We Don't Accept

- Anecdotal training advice without citations
- Proprietary or paywalled sources as sole references
- Unverified performance claims

---

## Pull Request Format

Title: `[Type]: Brief description`
- `Fix:` for formula corrections
- `Add:` for new content
- `Update:` for revised standards or coefficients

PR description should include the supporting source reference.
