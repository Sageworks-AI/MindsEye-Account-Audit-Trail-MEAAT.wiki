MEAAT: MIND'S EYE ACCOUNT AUDIT TRAIL
Complete Wiki (single page)

An enclosed, offline-capable accounting system. Its interface is a split screen of state cards (trial balance, balance sheet, income statement, cash flow, receipt) drawn as SVG slips.

Enclosed means: one git clone, one npm install, one command to run. No cloud accounts, no CDN, no web fonts, no network calls, no credentials in the repo.


CONTENTS

  1. Home
  2. Architecture
  3. Module Boundaries
  4. Ledger and Cards
  5. Space Layout Engine
  6. Resolve Layer
  7. Testing and Guards
  8. Roadmap
  9. Conventions


================================================================
1. HOME
================================================================

Status in one line

S0 is done. Files for S1 to S4 exist and are being stabilised batch by batch (see section 8, Roadmap). S5 onward has not started. The v1 server has no authentication and binds 127.0.0.1 only. Do not expose it.

Quick start

    npm install
    npm test            # node:test suites, then the boundary check
    npm run verify      # verify data/journal.jsonl hash chain

npm run report, npm run demo, npm run dev and npm start belong to later stages (S11 to S13) and are not usable yet.

Requires Node 20 or newer.

Licence

MIT. Builds on ideas and a client skeleton from MindsEye (MIT).


================================================================
2. ARCHITECTURE
================================================================

Core idea

Time is the coordinate. Money is the measured quantity. Every card is a pure function of (journal, time coordinate, parameters). A card never stores its own date; it receives one. A Tick is { date, seq }, so two entries on the same day still have a total order.

Three data layers

  Journal
    Location: core/ledger.mjs, store/journalFile.mjs, store/journalMemory.mjs
    Role: Append-only financial truth.

  Sequencer
    Location: sequencer/
    Role: Time-labelled events, advisory only. Nothing financial is read back from events.

  Card Store
    Location: store/cardStore.mjs
    Role: Derived cache of built cards.

Three brains, one bridge

  Ledger (folders: core/, store/)
    Decides what is shown: numbers, rows, checks.

  Space (folder: space/)
    Decides how much room each thing takes and where it sits. Sees counts, formatted strings, enumerations and integers. Never money values or ledger objects.

  Attention (folder: attention/)
    Decides appearance order: which pane is focus, near or far. Appearance only.

They meet only in bridge/. See section 3, Module Boundaries.

Three interface modes

Read, Input, Trail.

Design rules

  - Deterministic. The same journal and request give byte-identical cards, hashes and SVG. Wall-clock time exists only on Sequencer events. No randomness or clock in core, resolve, space, view or attention.
  - No floats. Money is an integer in minor units (default BWP, thebe, 100 per pula). Geometry is int64 centipoints.
  - Append-only. Corrections are reversal entries. No edit, no delete, no public mutable array.
  - No number reaches the screen except from a card builder. The command box and any AI layer produce validated requests only. They never compute numbers and never post without explicit human confirmation.
  - Every card carries checks. A failing check is visible on the card and makes npm run report exit non-zero (from S11).


================================================================
3. MODULE BOUNDARIES
================================================================

Enforced by scripts/check-boundaries.mjs. A passing run prints exactly:

    boundary check: OK

Who may import whom

  core         may import: node:* only
  store        may import: core
  sequencer    may import: nothing
  resolve      may import: space, bridge
  view         may import: space, bridge
  space        may import: nothing
  attention    may import: nothing
  bridge       may import: space, attention, and from core only core/schema.mjs
  server, demo may import: all areas
  app          may import: view, resolve, space, attention, bridge
  test, scripts may import: any

The schema route (stabilisation batch B5)

resolve needs to know the card types, their period kind and minimum tier, but must not import core. The route is:

    resolve  ->  bridge/schema.mjs  ->  core/schema.mjs   (plain data, no imports)

  - core/schema.mjs holds CARD_TYPES and imports nothing, ever.
  - bridge/schema.mjs re-exports it.
  - resolve/dates.mjs mirrors the pure date helpers from core/time.mjs; a parity test keeps the two identical.
  - plan() receives the cache-key function from its caller instead of importing the store.

The checker gains a file-level rule so bridge can reach core only through core/schema.mjs.

Precedence of specs

Base specification (Part 1) > Addendum A (space layer) > Addendum B (attention layer). Every conflict is recorded in the README under "Assumptions and conflict resolutions".


================================================================
4. LEDGER AND CARDS
================================================================

Ledger (core/ledger.mjs)

  - Entries are frozen and content-addressed: id is the SHA-256 of the canonical body including prevHash. Tampering with any byte invalidates every later entry.
  - Ledger.post(draft) validates and appends. Ledger.reverse(seq, { date, memo }) posts a mirror entry with reverses pointing at the original. A reversal cannot be reversed, and an entry can be reversed once.
  - Ledger.verify() walks the chain and returns { ok, head }, or { ok: false, firstBroken, reason }.
  - Ledger.resolveRef(ref): an integer is a seq, a non-empty string is an id.
  - Ledger.view(opts) returns a read-only LedgerView with asOfSeq, excludeSeq and overlay (an unposted draft for Input-mode preview). Views never mutate the parent.

Line rule

Each line has exactly one non-zero, non-negative safe-integer side. Stored entries carry both debit and credit with one set to 0, so validation counts a side as present only when it is non-zero. This lets stored lines be re-posted and journals reloaded.

Entry rules

At least 2 lines, a memo, a valid date, debits equal credits, non-zero value, and optional refs of string, number or boolean values.

Cards (core/cards/)

  trial_balance     period: instant   minimum tier: summary
  balance_sheet     period: instant   minimum tier: summary
  income_statement  period: range     minimum tier: summary
  cash_flow         period: range     minimum tier: summary
  receipt           period: entry     minimum tier: standard

Adding a card type means one file plus one registry line in core/cards/index.mjs, and the matching line in core/schema.mjs. Every row carries a stable id and refs { entries, accounts } so drill-down works from any row.

Impact (core/impact.mjs)

Builds a card twice, with and without one entry (view.exclude(seq)), and merges by section and row id. Each row gets { before, after, delta, touched }. Not supported for receipt or trial_balance.

Persistence (store/)

  - journalFile: JSONL, hash-chain verified on load
  - journalMemory
  - cardStore: derived cache keyed by type, params, period and journal head
  - trailStore

npm run verify runs scripts/verify-journal.mjs against data/journal.jsonl.


================================================================
5. SPACE LAYOUT ENGINE (space/)
================================================================

The space brain knows nothing about accounting. space/js/ is the complete JS twin and needs no compiler. A C++20 twin and wasm arrive in S5.

Units

  - Base unit: centipoint (cpt), 1/100 pt. 1 pt = 100 cpt. 1 CSS px = 75 cpt.
  - Lengths are BigInt (matches C++ int64_t). Scale factors are { num, den } BigInt pairs, den > 0, reduced by gcd.
  - Rounding: lengths floor; remainders go by largest remainder (Hamilton), ties to the lower index. Arithmetic is range-checked.

Paper sizes (pt)

  A3             842 x 1191
  A4             595 x 842
  A5             420 x 595
  US Letter      612 x 792
  80 mm roll     227 x variable
  58 mm roll     164 x variable

Aspect ratios are exact rationals.

Shape classes

  FULL     whole document
  HALF     a section group
  QUARTER  headline totals plus one section
  STRIP    one-line band

Each archetype in space/reference/documents.json declares dimensions for all four. Margins belong to the FULL page; no other shape may exceed FULL.

Stabilisation batch B4 narrows QUARTER to 420 pt and STRIP to 360 pt wide for archetypes whose FULL page is wider than 420 pt, so body text stays above MIN_BODY in a three-pane 1280x720 layout.

Constants

  MIN_BODY        675 cpt (9 px)
  DISPLAY_MAX     12 characters; longer amounts switch to "in thousands" with a header note
  focusTolerance  300 cpt (4 px)
  gutter          600 cpt (8 px)

None of these may be lowered to make a test pass.

Files

apportion, claim, fixed, metrics, paginate, params, rational, solve, templates in space/js/; reference data and loader.mjs in space/reference/.

Laws

L1 to L12 are tested in test/space/. L7 and L8 arrive with the bridge in S6. The anchor rule (L6): after a relayout the anchor stays within 300 cpt of its old screen position or inside the new rect.


================================================================
6. RESOLVE LAYER (resolve/)
================================================================

Turns a user request into a plan of panes, and panes into integer-pixel rectangles. Geometry here is integer px Numbers, never centipoint BigInts. Never mix them without an explicit conversion.

Files

  request.mjs  Validates requests against the card schema.
  command.mjs  Deterministic command grammar. No LLM interpreter ships in v1.
  plan.mjs     Builds a plan; the cache-key function is injected by the caller.
  layout.mjs   Pane rectangles for 1 to 4 panes.
  tiers.mjs    Tier selection by pane size.

Three-pane rule

One large pane takes 60 percent of the long axis, two stacked panes share the other 40 percent. Pane weights choose which pane is large (highest weight, ties to the lowest index) and split the two small panes. Parts always sum exactly to the span.

Import rules

resolve may import space and bridge only. Card type data comes from bridge/schema.mjs. See section 3, Module Boundaries.


================================================================
7. TESTING AND GUARDS
================================================================

Run all tests:

    npm test    # node --test (spec reporter), then node scripts/check-boundaries.mjs

Tests use node:test and node:assert (strict). No test framework dependency.

Test map

test/: boundaries, cache, cards, command, impact, layout, ledger, no-floats, persistence, property, resolve, scaffold, sequencer, trail.
fixtures/ledger.mjs (demo chart and buildDemoLedger, DEMO_PERIOD).
space/laws.test.mjs, space/reference.test.mjs.

Seeded randomness

Property tests use a seeded xorshift PRNG (see test/space/laws.test.mjs). Never Math.random or Date in core, resolve, space or view.

Constancy guards (batch B8)

  - G1 stage manifest. scripts/stages.json maps each stage to required files. The README status table must agree: every row marked done has all its files.
  - G2 API surface. Compares exported names of the public modules against test/golden/api-surface.json.
  - G3 golden outputs. Card hashes for the demo ledger and layout rectangles at fixed viewports are compared against test/golden/*.json.

Golden files are recorded on your machine with npm run golden:update and change only on purpose. Never edit them by hand.

Pass line

    boundary check: OK


================================================================
8. ROADMAP
================================================================

Stages

  S0   Scaffold, boundary checker, scaffold test ............ done
  S1   core/ v2 and tests ................................... files exist, stabilising
  S2   store/ and sequencer/ ................................ files exist, stabilising
  S3   resolve/ ............................................. files exist, stabilising
  S4   space/ JS twin and reference data .................... files exist, stabilising
  S5   space/ C++, wasm, parity ............................. pending
  S6   bridge/ .............................................. pending
  S7   attention/ JS twin and level table ................... pending
  S8   attention/ C++, wasm, CSS emitter .................... pending
  S9   conductor/ (Python, build-time only) ................. pending
  S10  view/ SVG renderers and snapshots .................... pending
  S11  Demo ledger and npm run report ....................... pending
  S12  server/ .............................................. pending
  S13  app/ (React and Vite) ................................ pending
  S14  Final integration and checklist ...................... pending

S1 to S4 become done in the README once stabilisation batches B1 to B9 all pass. Update this section at the same time.

Stabilisation batches

  B1  ledger line validation and LedgerView.byId
  B2  corrected no-floats, scaffold and impact tests
  B3  trail test and reference loader
  B4  three-pane 60 percent rule and narrower QUARTER and STRIP pages
  B5  schema route and boundary checker
  B6  anchor invariance
  B7  missing space tests
  B8  guards
  B9  README truth pass

Known v1 limits

No authentication; single currency; single writer; no period locking; no depreciation, accruals, tax, inventory or sub-ledgers; no LLM command interpreter.


================================================================
9. CONVENTIONS
================================================================

  - ESM .mjs, 2-space indent, single quotes, semicolons, LF line endings, trailing newline.
  - Named exports only. No default exports.
  - Tests: import { test } from 'node:test'; import { strict as assert } from 'node:assert';
  - Space geometry is BigInt centipoints (suffix n, 1 px = 75 cpt). Resolve geometry is integer px Numbers.
  - Seeded PRNG only. No Math.random or Date in core, resolve, space or view.
  - No floats in money or geometry.
  - No new dependencies. No network at runtime.
  - Files stay under about 300 lines. Every new file starts with a short header comment stating its purpose and the invariant it protects.
  - Never loosen a boundary rule, MIN_BODY, DISPLAY_MAX or a law threshold to make a test pass.
  - Never edit LICENSE.

END OF WIKI