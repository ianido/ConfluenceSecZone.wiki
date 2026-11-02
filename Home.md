# Secure Sections for Confluence

A **Forge-hosted macro for Confluence Cloud** that lets you put confidential rich-text sections inside a normal page
and give each section its **own permissions**, independent of who can view or edit the page.

> **Status: internal test candidate. Not production ready.** The app has been deployed and installed on a Forge
> development environment (2026-11-01), and the maintainer reported that **export and site search work correctly**
> (the protected text did not appear). Most other real-site checks are still pending and several security properties
> are verified only against test doubles. See [[Security and Status]].

![Secure section not set up](https://raw.githubusercontent.com/ianido/ConfluenceSecZone/main/docs/screenshots/01-setup-wizard.png)

## In one minute

- Insert the macro with `/Secure Section` on any page.
- Whoever sets it up becomes its first administrator.
- Only the people and groups you add can read the content, even if others can edit the page.
- Everyone else sees a "This section is protected" notice and **no content**.
- The text is stored in the app's own Forge storage, not in the page body. By design it therefore does not travel in
  page history, exports, search, shared copies or notifications. Export and site search were checked on a real site
  and work correctly; the other paths are still pending, see [[Security and Status]].
- Nothing leaves Atlassian: no external servers, no analytics.

## Pages in this wiki

| Page | What you find there |
| --- | --- |
| [[Problem and Solution]] | What problem this solves and how it works |
| [[Installation]] | Requirements, scopes, and the steps to install on a development site |
| [[User Guide]] | Using the macro, with a screenshot tour of every screen |
| [[Administrator Guide]] | Roles, copying pages, recovery, diagnostics, data retention, limits |
| [[Security and Status]] | What is verified, what is not, and known limitations |
| [[Contributing]] | How to send a change (pull requests only) |

## Quick facts

| | |
| --- | --- |
| Platform | Atlassian Forge (Node.js 24 runtime), Confluence Cloud |
| Module | One macro, **Secure Section** (Custom UI with a resolver backend) |
| Storage | Forge Key-Value / Custom Entity Store (`storage:app`) |
| Languages | English and Spanish (follows the user's Confluence language) |
| Theming and accessibility | Follows Confluence light/dark theme; keyboard accessible |
| License | [MIT](https://github.com/ianido/ConfluenceSecZone/blob/main/LICENSE) |
| Repository | https://github.com/ianido/ConfluenceSecZone |
