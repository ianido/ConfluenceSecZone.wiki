# Problem and Solution

## The problem

Confluence permissions are **per page** (and per space). That makes it hard to keep one paragraph of a shared page
confidential:

- A person who can **edit** a page can read everything on it, including text meant only for a few people.
- Splitting confidential text into a separate restricted page breaks the flow of the document and is easy to forget.
- Text inside a page body also travels: **page history**, **exports** (PDF and Word), **search**, **notification
  e-mails**, **page copies** and space exports all carry it.

Typical cases: salary or HR details in a team page, a legal remark in a project plan, incident details that only
some people may see, customer information inside a runbook.

## The solution

A **Secure Section** is a macro whose content is **not in the page**. It lives in the app's Forge storage and is
released by the app only after it checks, on the server, that the current user is allowed to read it.

Two independent checks must both pass:

1. The user can **view the page** (Confluence page permissions are always checked).
2. The user holds a **grant on the section** (View, Modify or Administrator), as a person or through a group.

Anyone else sees "This section is protected" and nothing else.

## How it works

```
Browser (Confluence page)
  └─ Macro UI (React + Tiptap editor, text-only renderer, Forge Custom UI)
        └─ Resolver (Forge backend functions)
              ├─ Authorization: page access (Confluence API, as the current user) + section roles
              ├─ Domain service: binding, versions, audit, retention
              └─ Forge storage (Custom Entity Store)
```

- **Server-side authorization.** The browser is never trusted: the identity comes from the Forge context, payload
  fields that claim an identity are ignored, and a missing or malformed context fails closed.
- **Copy protection.** Each macro is *bound* to its section. A copied page, a moved page or a duplicated macro shows
  as **not set up** and cannot read the original content until someone with access reuses it on purpose. A new macro
  cannot take over an existing section.
- **Versioned content.** Every save creates a version; restoring a version creates a new one and never deletes the
  old one. Concurrent edits are detected and nothing is overwritten silently.
- **Audit trail.** Administrators can see who changed what (never the content). Entries are hash-chained so
  tampering is detectable.
- **Safe content.** Only a text document model is accepted; scripts, unsafe links and unknown nodes are rejected and
  the renderer shows text only.
- **Exports.** The page export (ADF) contains a placeholder instead of the protected text. Export and site search were
  checked on a real site by the maintainer (2026-11-01) and work correctly; email, notifications, page history, space
  export and AI search are still to be checked.
- **Privacy.** No plaintext content in logs, audit, revision metadata, storage keys or browser storage; the app
  reports personal data as Atlassian requires.

## What it does not do

- It does not replace page or space permissions: both apply.
- It is a permission feature, not an encryption product.
- Anyone who can read a section can copy what they read; the audit trail records it.
- Someone who can see the page can see **that** a protected section exists (a "protected" card is shown).
- A person with page edit rights can delete or move the macro. The section data is kept and an administrator can
  re-attach it.
- A Confluence **site administrator** can recover a section that has no administrators left, but that does not give
  them the content (see [[Administrator Guide]]).
