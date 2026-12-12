# SEO Directory plugin for Claude

This plugin connects Claude to [SEO Directory](https://seodirectory.io), a directory of software products that founders
submit and that go through a review before they are listed. With it, Claude can search the listed products by keyword,
category or tag, read a product's full listing, show the next launch days and the places left on each, and prepare a
submission draft that you finish on the site.

It is read-only. It cannot submit, edit or delete a listing, reserve a launch date or take a payment, and it needs no
account.

## What it contains

- A connector to the remote MCP server at `https://seodirectory.io/mcp` (no sign-in), declared in `.mcp.json`.
- One skill, `seo-directory`, that tells Claude how to use the six tools: `search_listings`, `get_listing`,
  `list_categories`, `list_launch_dates`, `check_launch_date` and `prepare_submission_draft`.

## What it sends and stores

The plugin runs no code on your computer. When you ask Claude something that needs the connector, Claude sends the
search words, the slug, the date or the submission details you typed to `https://seodirectory.io/mcp`, and nothing else.
The server stores no searches, drafts or chats; it counts requests per caller with a hashed network address to limit
abuse. See the [privacy policy](https://seodirectory.io/privacy) and the
[connector page](https://seodirectory.io/ai-assistants).

## Examples

- "Find AI products listed on SEO Directory."
- "Which launch days are coming up, and do they have places left?"
- "Check my product details and prepare a submission draft."

## Support

Write to support@seodirectory.io. Terms of service: https://seodirectory.io/terms.

## License

MIT. See `LICENSE`.
