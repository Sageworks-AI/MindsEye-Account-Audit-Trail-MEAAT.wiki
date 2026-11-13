# MEAAT: Mind's Eye Account Audit Trail

An enclosed, offline-capable accounting system. Its interface is a split screen of **state cards** (trial balance, balance sheet, income statement, cash flow, receipt) drawn as SVG slips.

Enclosed means: one `git clone`, one `npm install`, one command to run. No cloud accounts, no CDN, no web fonts, no network calls, no credentials in the repo.

## Pages

- [[Architecture](https://claude.ai/chat/Architecture)](Architecture): three brains, one bridge, three data layers
- [[Module Boundaries](https://claude.ai/chat/Module-Boundaries)](Module-Boundaries): who may import whom, and how it is enforced
- [[Ledger and Cards](https://claude.ai/chat/Ledger-and-Cards)](Ledger-and-Cards): the append-only journal, hash chain, views, card types
- [[Space Layout Engine](https://claude.ai/chat/Space-Layout-Engine)](Space-Layout-Engine): centipoints, shape classes, tiers, solver constants
- [[Resolve Layer](https://claude.ai/chat/Resolve-Layer)](Resolve-Layer): requests, plans, commands, pane layout
- [[Testing and Guards](https://claude.ai/chat/Testing-and-Guards)](Testing-and-Guards): test map, conventions, constancy guards
- [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap): stages S0 to S14 and current status
- [[Conventions](https://claude.ai/chat/Conventions)](Conventions): code style and hard rules

## Status in one line

S0 is done. Files for S1 to S4 exist and are being stabilised batch by batch (see [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap)). S5 onward has not started. The v1 server has no authentication and binds `127.0.0.1` only. Do not expose it.

## Quick start

```
npm install
npm test            # node:test suites, then the boundary check
npm run verify      # verify data/journal.jsonl hash chain
```

`npm run report`, `npm run demo`, `npm run dev` and `npm start` belong to later stages (S11 to S13) and are not usable yet.

Requires Node 20 or newer.

## Licence

MIT. Builds on ideas and a client skeleton from MindsEye (MIT).

