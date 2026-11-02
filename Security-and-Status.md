# Security and Status

## Status

**Internal test candidate.** Complete enough to be tested by people on a dedicated Forge development site. It is
**not** a Marketplace candidate and must not be described as production ready.

### Real-site results so far

| Date (UTC) | What | Result |
| --- | --- | --- |
| 2026-11-01 | `forge lint` | Passed, "No issues found" |
| 2026-11-01 | Deploy to the `development` environment (version 2.0.0) and install on a Confluence Cloud site | Done; installation shown as Up-to-date |
| 2026-11-01 | **Export and site search** (part of check S8) | **Reported by the maintainer as working correctly: the protected text did not appear** |

The export and search result is a manual check by the maintainer. No screenshots, users, export formats or search terms
are stored in the repository yet, so it is recorded as reported, not as documented evidence. Recording it is tracked in
`docs/QA_MATRIX.md` (results log).

## Verified offline

Our logic is checked against an in-memory atomic store and a scripted Confluence double (260 automated tests plus 6
browser tests):

- Denied users, including page editors, never receive content from any resolver function. Malformed or missing trusted
  context fails closed; identity fields in payloads are ignored.
- Copied pages and macros render as not set up; a new macro cannot hijack an existing section.
- The final-administrator rule and optimistic ACL updates hold under simulated concurrency; role escalation is blocked.
- Content validation rejects scripts, unsafe URLs and unknown nodes; the renderer shows text only; hostile pasted HTML
  is neutralised in a real browser.
- No plaintext content in logs, audit, revision metadata, storage keys or browser storage.

## Not verified yet (needs a real site)

| Check | Question | Status |
| --- | --- | --- |
| S1 to S3 | Stability of the macro and page identifiers; behaviour when copying, moving, restoring and drafting pages | Not executed |
| S4, S5 | Real storage transaction and concurrency behaviour | Not executed |
| S6 | Editor behaviour inside the Forge iframe in different browsers | Not executed |
| S7 | Scopes against the endpoints used; group grants | Not executed |
| S8 | Export and site search | **Reported OK (2026-11-01)** |
| S8 (rest) | E-mail and share, notifications and digests, page-history diff, space export, AI search | Not executed |

The full plan is `docs/QA_MATRIX.md` in the repository. Until the rest is executed, do not put truly sensitive
information in a section.

## Accepted trade-offs

- Site-administrator recovery can nominate a new administrator for an orphaned section (audited, typed confirmation).
- Someone with View can copy the content they can read.
- A person who can see the page can see that a protected section exists.
- Page edit rights can delete or move the macro; the data is kept and can be re-attached.
- The audit trail is tamper-evident, not immutable.

## Reporting a vulnerability

Do not open a public issue. Use the private form:
https://github.com/ianido/ConfluenceSecZone/security/advisories/new

More detail: [docs/SECURITY.md](https://github.com/ianido/ConfluenceSecZone/blob/main/docs/SECURITY.md) and
[SECURITY.md](https://github.com/ianido/ConfluenceSecZone/blob/main/SECURITY.md).
