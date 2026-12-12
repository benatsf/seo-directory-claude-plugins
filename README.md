# SEO Directory plugins for Claude

Plugins that connect Claude to [SEO Directory](https://seodirectory.io), a directory of software products that founders
submit and that go through a review before they are listed. Each folder is one plugin: a connector to a remote,
read-only MCP server (no sign-in, no secret) and a skill that tells Claude how to use its tools.

| Plugin | Site | Server | Docs and support |
| --- | --- | --- | --- |
| [`seo-directory`](seo-directory) | https://seodirectory.io | `https://seodirectory.io/mcp` | https://seodirectory.io/ai-assistants |

What the `seo-directory` plugin lets Claude do: search the listed products by keyword, category or tag, read a product's
full listing, show the next launch days and the places left on each, and prepare a submission draft that you finish on
the site. It cannot submit, edit or delete a listing, reserve a launch date or take a payment.

To try a plugin on your own computer, point Claude Code at its folder: `claude --plugin-dir seo-directory`. To use the
server without the plugin, add `https://seodirectory.io/mcp` as a custom connector in Claude.

Privacy policy: https://seodirectory.io/privacy. Terms: https://seodirectory.io/terms. Support: support@seodirectory.io.

## License

MIT. See [LICENSE](LICENSE).
