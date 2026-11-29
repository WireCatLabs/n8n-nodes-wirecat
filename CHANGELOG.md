# Changelog

Notable changes to `@wirecat/n8n-nodes-wirecat`, one section per version, newest first. Versions follow
[semantic versioning](https://semver.org/); before `1.0.0` a minor release may change the node's parameters.

## 0.1.0 — 29.11.2026

### Added

- **The WireCat node sends leads, deals, people and organizations into wcat.** Each item becomes one records
  envelope with its pipeline, contact and company, and the same ID sent again updates the record instead of adding
  another. A lead never overwrites what a Person or Organization node sent, a pipeline's stages change only when you
  set them, and an amount like `1,500` that reads two ways stops the node. See [What it does](README.md#what-it-does).
- **Delete tells wcat the source deleted a lead or deal.** A record wcat never had gives `status: "not_found"`.
- **A records envelope goes in as it is**, to import or only to check what an import would do.
- **Search wcat, run a command that only reads, and list the commands** from a workflow or an AI agent.
- **The WireCat OAuth2 API credential** registers n8n with wcat by itself; you type the login code wcat shows.
- **Three example workflows** to import: a webhook lead, a form lead and a CRM deal. The webhooks check a header and
  answer only `{"ok": true}`. See [examples](examples).
