---
title: "Feature Guide"
description: "How to use spaces, notes, todos, contacts, account books and the open platform."
canonical_url: "https://docs.towerta.com/en/features/feature-guide"
---
# Feature Guide

> How to use spaces, notes, todos, contacts, account books and the open platform.

## Spaces: keep content separated

A space is the basic container for content. Every note, todo, contact and account book belongs to a space, and lists only show items from the currently selected space.

- Create and rename spaces in "Spaces".
- Pick a space when creating content — items cannot be saved without one.
- A default space exists as a fallback. Before regular use, split content by purpose, e.g. "Work", "Reading", "Life".

## Notes

- The editor is block-based rich text with headings, lists, quotes, code blocks and images.
- Edits autosave on the edit page. If a save fails, the editor tells you and you can keep editing once the connection recovers.
- Every save creates a new revision. Open "Revision history" on a note to see past revisions, conflict copies and deletions.
- If the same note is edited in two places, the later submitter gets a version conflict warning instead of silently overwriting the other side.

## Todos

- Each todo has a title, description, status, priority (low / medium / high) and due time.
- Statuses are pending, completed and canceled; the list can be filtered by status and keyword.
- With a due time set, the server maintains the reminder time; real-time push is not guaranteed on the client.

## Contacts

- Record name, phone, email, company, job title and notes.
- Each contact can carry custom fields for details a business card does not cover.
- Contacts are isolated by space as well.

## Account books

- The current version provides account book management: create books for different purposes and tag each with a space.
- Transaction entries and statistics will arrive in a later release.

## Cross-device and sync

- Web app data is stored on the server, so signing in on another device shows the same content.
- Edits are revision-based: the server checks the revision on submit and keeps conflicting versions as conflict copies instead of discarding either side.
- The desktop app will support offline editing and conflict resolution; this page will be updated when it ships.

## Settings

- **Profile**: view username and nickname, change the preferred time zone.
- **Account security**: see signed-in devices and sign out one or all other devices remotely.
- **Preferences**: switch light / dark theme and interface language.
- **Open platform**: create API keys and review call logs.

## Not available yet

Knowledge graph, AI assistant, habit tracking, weight tracking and the editing workspace are planned. Their entries currently show "under development".


## Sitemap

See the full [sitemap](https://docs.towerta.com/sitemap.md) for all pages.
