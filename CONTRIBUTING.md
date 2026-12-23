# Contributing

Thank you for helping improve this list. It covers governing AI systems and AI agents in financial services: regulation and supervisory guidance, frameworks and standards, open-source tooling, and research, benchmarks and datasets.

## What belongs here

An entry is accepted when all of the following hold:

- **It is relevant.** It helps someone govern, control, test, document or supervise AI used in financial services. General AI tooling is fine when it addresses a governance need (guardrails, policy enforcement, audit trails, model risk, fairness, explainability, evaluation, red teaming).
- **It is primary or authoritative.** For regulation, link to the regulator's or legislator's own page, not a law firm summary or news article.
- **It is open.** Tooling must be open source under an OSI-approved licence, or under a clearly stated open licence for documents and data. Commercial product pages without open-source substance are not accepted. Mark paywalled documents with `(paywalled)`.
- **It is alive.** Repositories should not be archived and should show activity in the last 12 months, unless the entry is a reference implementation from a regulator or standards body; note the last update year in that case.
- **Every link works.** No dead links, redirects to unrelated pages, or link shorteners.

## Format

```markdown
- [Name](https://example.org/) - One factual sentence ending with a period.
```

- Use the project's or document's own name.
- Write one plain-language sentence that says what it is or does. Keep it factual: no superlatives ("best", "leading", "powerful"), no marketing, no pricing.
- Regulation entries start the description with a jurisdiction tag in backticks: `INTL`, `EU`, `UK`, `US`, `AU`, `CA`, `HK`, `IN`, `KR`, `NZ`, `SG`. Add a new two-letter code if needed.
- Prefer the repository URL for tooling and the regulator's landing page for documents.
- Keep entries in **alphabetical order** within their section (case-insensitive).

## Pull requests

- **One entry per pull request.** This keeps review and discussion focused.
- Use the title `Add <Name> to <Section>` (or `Update` / `Remove`).
- Say in the description why the entry fits and, for tooling, its licence and date of last commit.
- **Disclose affiliation.** If you maintain, work for or are paid by the project or organisation you are adding, say so. Affiliated entries are welcome when they meet the criteria; they are marked "(maintained by ...)" where relevant and must not dominate a section.
- **AI-assisted pull requests are fine**, provided a human has opened and checked every link and read the sentence for accuracy before submitting. Say in the description that you did this.
- **The link check must pass.** The `Links` workflow runs on every pull request; a failing check blocks merging.

To remove or correct an entry (for example, a withdrawn rule or an archived repository), open a pull request explaining what changed, with a link to the source.

## Code of conduct

Be respectful and constructive. Disagreements about inclusion are settled against the criteria above.

## Licence

By contributing, you agree to dedicate your contribution to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
