# Administrator Guide

For Confluence site administrators and section administrators.

## What the app adds

One macro, **Secure Section**. Content typed into it is stored in the app's Forge storage, **not** in the Confluence
page. Page permissions and section permissions are separate and **both** apply: a person must be able to view the page
**and** hold a grant on the section. The app sends no data outside Atlassian.

## Roles

| Role | Can |
| --- | --- |
| View | Read the content |
| Modify | View, edit content (also needs page edit permission), see history, restore versions |
| Administrator | Modify, manage permissions, see the activity log, delete the section, reuse or copy references |

## Copying pages

A copied page shows the macro as **not set up**. To reuse the content, an administrator of the original shares its
reference (Help tab) and a page editor attaches it (administrators of the original only), or copies its content into a
new independent section (needs View on the original).

## If nobody can administer a section any more

If every administrator was deactivated or removed, a Confluence **site administrator** can recover the section from the
macro's Help/Diagnostics area: type the confirmation word and nominate a new administrator. This is audited permanently
and works only when no active administrator remains. The site administrator does not automatically see the content;
whoever they nominate controls access.

## Diagnostics

Site administrators see a Diagnostics screen: schema version, counts and health checks (a storage round trip). It never
shows content or permission details.

## Data retention

- Uninstalling removes the macro from use. Atlassian's data retention rules apply to Forge storage; confirm the current
  period with Atlassian before promising a deletion timeline.
- Content was never in page bodies, so page history holds only the (empty) macro node.
- Inside the app: deleted sections are kept 30 days and then purged with their history; older revisions (more than 365
  days or beyond 50) and activity entries (older than 730 days) are pruned daily.

## Limits

150 KB per document, 500 grants and 20 pages per section, 100 secure macros bound per page.

## Cost and usage

Forge charges only usage above a monthly free allowance, billed to the Developer Space that owns the app. See
**Usage and charges** in the Developer Console.

## Uninstall

See [[Installation]].
