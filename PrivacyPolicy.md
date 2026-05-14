# Privacy Policy — Jira → Trello Duplicator

_Last updated: 2026-05-14_

This Chrome extension ("the extension") is a personal-productivity tool that
copies the Jira ticket you are viewing into a Trello card.

## What data the extension handles

- **Jira ticket content** (title, description, attachments, comments, status,
  assignee, reporter, priority) is read from the Jira tab you have open and
  sent **only** to your Trello account via `https://api.trello.com/`.
- **Your Trello API key & token** and your settings (board mappings, status
  rules, priority labels, archive statuses) are stored locally in your
  browser via `chrome.storage.local`.
- **A small map of created cards** (Jira key → Trello card id) is stored
  locally so the extension can offer status sync the next time you open the
  same ticket. Capped at 1000 entries.

## What the extension does NOT do

- It does **not** send your data to any third-party server, analytics
  service, or to the extension author.
- It does **not** track your browsing.
- It does **not** sell, share, or transfer any user data.
- It does **not** use remote code.

## Permissions

- `activeTab`, `scripting` — read the Jira ticket on the tab you click from.
- `storage` — save your Trello credentials and preferences locally.
- `host_permissions` for `*.atlassian.net` and `api.trello.com` — required
  to read the ticket and create the card.
- Optional broad host permission (`http://*/*`, `https://*/*`) — only
  requested when you click "Enable on any Jira domain" in Settings, to
  support self-hosted Jira on a custom domain.

## Contact

Questions or removal requests: open an issue on the project repository.
