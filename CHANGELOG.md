# Changelog

Per-release record of price additions and corrections (supersedes), so the history of what changed
and why is auditable. Hand-maintained for now (the export bot cuts the release tags + the
`data/ai-price-index/` artifacts; this file is updated alongside coverage work). Full provenance for
every price lives in `data/backfill/<provider>.md` and in each record's `source_url` /
`last_validated_at`.

## Gemini 3.6 and 3.8 Flash promotion ends; Codestral 25.08 retired - 2027-01-02

- `google` gemini-3.6-flash and gemini-3.8-flash: $0.75 -> $1.50 input, $3.75 -> $7.50 output, $0.075 ->
  $0.15 cached input per 1M tokens, effective 2027-01-01. Google announced the date in 2026 and its
  pricing page still shows both halves ("$0.75 through December 31, 2026. $1.50 starting January 1, 2027.").
- The google collector read the first price in such a cell, which is the expired one from the switch date
  on. It now reads the clause in force on the day of the run. It also reads the over-200k tier of
  gemini-3.1-pro-preview again, which it had been dropping; those prices are unchanged.
- `mistral` codestral-25.08: closed at 2026-12-31, its retirement date. No replacement named.
- The alibaba collector stopped on 2026-12-31, when Alibaba rewrote its Context Cache doc. It now reads the
  cache multipliers (125% write, 10% hit) from the pricing doc, where they moved. No price changed. The
  rewrite also dropped the list of models that are not on those multipliers and the published qwen4-max
  cache table; the listed models stay underived and the qwen4-max rows keep their last published values.

## New model: Gemini Helium - 2026-12-22

- `google` gemini-helium: $1.50 input / $7.50 output / $0.075 cached input per 1M tokens, effective
  2026-12-18 (Gemini API release notes). Same rates as gemini-4-hydrogen, which it succeeds.
- Google dropped the version number from its Gemini 4 headings ("Gemini Carbon"), and the google
  collector required one, so it stopped reading gemini-4-carbon, gemini-4-neon and gemini-4-hydrogen
  and missed this launch. It now reads both forms and fails when a priced Gemini section matches neither.
  The three Gemini 4 prices are unchanged.

## New models: Claude Opus 5.6 and Sonnet 5.6, Mistral 5 Nano and Flash, GPT-6.2 Cyber, GPT-6.3 Astra for Law - 2026-12-22

- `anthropic` claude-opus-5-6: $4 input / $20 output / $0.20 cache read / $5 5m write / $8 1h write;
  claude-sonnet-5-6: $2 / $10 / $0.10 / $2.50 / $4. Both effective 2026-12-21 (release notes). Cache
  reads are 0.05x input on both, not the usual 0.1x.
- `mistral` mistral-5-nano: $0.105 input / $0.0125 cached input / $0.30 output; mistral-5-flash: $0.21 /
  $0.025 / $0.60. Public Preview, effective 2026-12-17 (Mistral changelog).
- `openai` gpt-6.2-cyber: $40 input / $2 cached / $50 30m write / $100 12h write / $200 output, long
  context $80 / $4 / $100 / $200 / $300, effective 2026-12-21 (API changelog). Restricted access.
- `openai` gpt-6.3-astra-law: same rates as gpt-6.3-astra, effective 2026-12-22 (first observation; no
  launch date published). Promotional through March 31, 2027, with no later price published.
- `mistral` mistral-small-4, ministral-3-14b, ministral-3-8b and ministral-3-3b: `cache_read` closed at
  2026-11-27, when Mistral's pricing page began showing "-" for cached input. Input and output are
  unchanged and stay open.
- The openai collector read nothing on 2026-12-21: OpenAI's bundle now writes the 12h cache-write helper
  with destructured arguments. The rule itself is unchanged (input x 2.5) and is still asserted.

## New model: Amazon Ergo 1.0 - 2026-12-04

- `amazon` ergo-1.0: $1.00 input / $3.00 output / $0.03 cache read / $1.25 30-minute cache write
  per 1M tokens, Global cross-region inference, Standard tier, effective 2026-12-01 (AWS What's New:
  "Posted on: Dec 1, 2026"). Read from the AWS Bedrock Price List API and matching the Bedrock model
  card; the US CRIS rate is 10% higher ($1.10 / $3.30). The sentinel had listed it as detected but
  awaiting a first-party price because the amazon collector only knew the Nova usagetype scheme; it now
  also reads Ergo's "mantle" SKUs, so Ergo is price-checked like Nova.

## New rates: GPT-6 Cyber long-context cache writes - 2026-12-03

- `openai` gpt-6-cyber: `tier2_cache_write` $50 and `tier2_cache_write_12h` $100 per 1M tokens, from
  2026-12-03. The pricing page's long-context row showed "-" in both write columns on 2026-12-02 and
  now publishes them; the model page states the same figures. effective_from is the page's
  last-modified stamp.
- The mistral collector's Z.ai rule now also matches hyphenated names ("GLM-5.4"), so Z.ai models
  resold on Mistral's page stay out of the Mistral index as before.

## Price changes: Gemini 4 Argon and Carbon doubled, GPT-5.6 Sol promotion ended; Codestral deprecated - 2026-12-02

- `google` gemini-4-argon and gemini-4-carbon: $2.00 / $10.00 / $0.10 cached -> $4.00 / $20.00 /
  $0.20 from 2026-12-01, the date Google's pricing page announced ("$2.00 through November 30, 2026.
  $4.00 starting December 1, 2026."). The `announced_change` on the six open rows reached its date and
  failed scheduled validate run 46799508566; the page read 2026-12-02 shows the new rates with no end
  date, so the old rows close at 2026-12-01 and new rows open.
- `openai` gpt-5.6-sol: the August promotional cut ended. All ten open rows move back up: $4 -> $5
  input, $20 -> $30 output, $0.40 -> $0.50 cached, $5 -> $6.25 30m write, $10 -> $12.50 12h write;
  long context $8 / $30 / $0.80 / $10 / $20 -> $10 / $45 / $1.00 / $12.50 / $25, from 2026-12-01.
  The pricing page had said "GPT-5.6 Sol's promotional pricing is available until November 30, 2026."
  (read 2026-11-20); the page itself lagged, with price-sentinel run 46568612138 (2026-12-01 03:27 UTC)
  still reading the promo rates and a last-modified stamp of 2026-12-02 02:25 UTC. The changelog has
  no entry for the end. (First recorded from 2026-12-02 in #104, corrected to the stated date.)
- `mistral` codestral-25.08: left docs.mistral.ai/inference/pricing between sentinel runs 46389609973
  (2026-11-30) and 46568612138 (2026-12-01), which broke the mistral collector. docs.mistral.ai/models
  lists it deprecated 2026-11-30, retiring 2026-12-31, no alternative. Rows stay open with a note (still
  billable); the collector's PAGE_ABSENT map exempts it until 2026-12-31 and fails after, so the rows
  get closed at retirement.
- `google` gemini-2.5-pro and gemini-2.5-flash: closed at 2026-12-01, the date Google's release
  notes give for routing every API request to `gemini-3.8-flash` and `gemini-3.5-flash-lite`
  respectively, billed at those models' rates. Both rows carried "Re-check on 2026-12-01" in a note
  only, so validation could not catch them; the pricing page read 2026-12-02 no longer lists either.
  `gemini-2.5-flash-lite` is not deprecated and stays open.

## Engine: per-request prompt-length tiers (Claude Haiku 5.5) - 2026-11-17

- New `usdForRequest` / `usdForRequestRaw`: price ONE request and bill it entirely at the `tier2_*`
  rates when its prompt (input + cache read + cache writes) is over the provider's threshold.
  `PROMPT_TIER_THRESHOLDS` lists only published thresholds: `anthropic` 100,000 tokens (Claude Haiku
  5.5). Also exported: `tier2RateAt`, `promptTokens`.
- `usdForRollup` / `usdForRollupRaw` are unchanged: a rollup cannot show which requests crossed the
  threshold, so it prices at the base tier and is a lower bound for a tiered model.
- `examples/pricing-vectors.json`: each vector is now defined as one request, and two Haiku 5.5
  vectors pin the boundary (exactly 100,000 prompt tokens stays base; over it bills at tier2).
  BudgetClaw's `CostForModelAt` already reproduces both.

## New models: Gemini 4 Carbon, Gemini 4 Hydrogen, Qwen4-Max; openai collector repaired - 2026-11-16

- `google` gemini-4-carbon: $2.00 input / $10.00 output / $0.10 cached input, effective 2026-11-10
  (GA per the Gemini API release notes). Introductory pricing: Google's page doubles it to $4 / $20 /
  $0.20 on 2026-12-01, carried in `announced_change` (not yet a price), same shape as Gemini 4 Argon.
- `google` gemini-4-hydrogen: $1.50 input / $7.50 output / $0.075 cached input, effective 2026-11-12
  (GA per the release notes). No dated change on the page.
- `alibaba` qwen4-max: $1.50 input / $4.50 output, International scope, effective 2026-11-16 (Alibaba's
  Model releases and updates). Cache rates are READ from the pricing doc's own qwen4-max cache-price
  table, not derived: $0.075 cache read (`cache_read`, explicit and implicit alike; 5% of input, not
  the 10% general rule), $1.875 5-minute write (`cache_write_5m`), $3.00 1-hour write
  (`cache_write_1h`). The Context Cache doc names qwen4-max as an exception priced in the console;
  the pricing doc publishes the numbers.
- The `alibaba` collector now reads a captioned per-model cache-price table when one sits in the same
  region block as the model's International row, and its exception parse admits "qwen4-max: Explicit
  cache ...". Without both, tracking qwen4-max would have derived a $0.15 cache read.
- The `openai` collector threw "PIN model gpt-4o not found" from price-sentinel run 43386328275
  (2026-11-13 07:31 UTC; last clean run 43301983540, 2026-11-12 20:36 UTC). OpenAI began sending
  deprecated rows' model name as an object (`{label, deprecated}`) instead of a string, so 8 tracked
  models went unread. Repaired; the re-run emits all 30 tracked models and reports 0 price changes, so
  no current OpenAI rate differs from what we publish. The pricing page now marks gpt-4o, gpt-4o-mini, gpt-4.1, gpt-5,
  gpt-5.1, gpt-5.4-nano, o3 and o3-pro deprecated; OpenAI's deprecations page schedules shutdowns from
  2026-12-11. Records stay open until those dates.

## Addition: gpt-6-cyber long-context rates; openai collector repaired - 2026-11-10

- `openai` gpt-6-cyber: added the long-context (more than 272K input tokens) standard rates OpenAI now
  publishes, $40 input / $150 output / $4 cached input (`tier2_input`, `tier2_output`,
  `tier2_cache_read`). On 2026-11-09 the pricing page showed "-" for them; effective_from is the
  2026-11-10 observation date. No long-context cache write is published, so none is recorded.
- OpenAI folded its Cyber, Life sciences and Legal pricing sections into the Specialized-models table,
  whose cache-write column split into "30m write" / "12h write". The `openai` collector now reads that
  table by the main table's column labels, including each group's long-context rates.

## New model: Muse Ember (Meta Model API) - 2026-11-10

- `meta` muse-ember-1.0 (alias muse-ember, Standard mode only), priced by request length: up to 200K
  input tokens $0.10 input / $0.50 output / $0.004 cached input; over 200K input tokens the whole
  request is billed at $0.30 / $1.50 / $0.012 (`tier2_input` / `tier2_output` / `tier2_cache_read`).
  effective_from 2026-11-09 is the first first-party observation (absent at price-sentinel run
  42579926226, 07:31 UTC; on the page by run 42715293583, 22:49 UTC), not a stated launch date.
- Sentinel collector `meta` now reads a two-tier input-token table by its column labels and tracks
  muse-ember-1.0.

## New models: Claude Fable 5.2 and Claude Mythos 5.2 - 2026-11-10

- `anthropic` claude-fable-5-2 and claude-mythos-5-2 at $8 input / $40 output, cache writes $10 (5m)
  and $16 (1h), cache reads $0.20, read from Anthropic's
  [pricing page](https://platform.claude.com/docs/en/about-claude/pricing). That is 20% below
  Fable 5.1 / Mythos 5.1 ($10 / $50), which keep their rows. The cache-read rate is 0.025x base input,
  as on 5.1. Mythos 5.2 is limited availability (Project Glasswing) at the same rates.
- effective_from 2026-11-09 is the first first-party observation (price-sentinel run 42715293583);
  the page did not list either model at 07:31 UTC the same day (run 42579926226) and states no launch date.
- Not recorded: fast mode ($16 / $80) and Batch API ($4 / $20) rates; the schema has no variation for
  either, on any model.

## New provider: Meta (Meta Model API); correction: Llama 3.3 70B history - 2026-11-09

- New provider **`meta`**: Meta's own Model API prices, read from
  [dev.meta.ai/docs/pricing-rate-limits](https://dev.meta.ai/docs/pricing-rate-limits). muse-spark-1.1,
  muse-spark-1.2 and muse-spark-1.3 at $1.25 input / $4.25 output / $0.15 cached input;
  muse-spark-1.2-contributor and muse-spark-1.3-contributor (Contributor mode, which lets Meta train on
  your content) at $0.10 / $0.20 / $0.002; muse-wonder-1.0 (alias muse-wonder) at $4 / $20 / $0.20.
  Start dates come from Meta's dated launch posts, or the earliest Wayback capture of the pricing page
  where no post states the date or rate. Evidence in `data/backfill/meta.md`.
- Not added: Muse Spark Open and Muse Glimmer (open weights, no Meta price) and Muse Image, Muse Voice
  Transcribe and SAM 3.1 (not per-token).
- New sentinel collector `meta`; OpenRouter's `meta/` vendor now maps to `meta` instead of `meta-llama`.
- `meta-llama` llama-3.3-70b: added the $0.88 Together interval (2025-01-31 to 2026-06-14, Wayback
  capture 20250131230329) and corrected the $1.04 interval to start 2026-06-14, the first capture showing
  it, instead of our 2026-06-22 observation date. Supersedes the 2026-06-22 rows. Evidence in
  `data/backfill/meta-llama.md`.

## Correction: Llama intervals closed at Together's removal dates - 2026-11-09

- `meta-llama` has no first-party price; it was priced at Together AI as reference host. Together's
  [deprecations page](https://docs.together.ai/docs/deprecations) lists all five tracked models as
  removed from serverless inference. Closed: llama-4-scout and llama-3.1-405b at 2026-02-06,
  llama-3.1-8b at 2026-03-06, llama-4-maverick at 2026-03-31, llama-3.3-70b at 2026-10-22. No
  meta-llama model has a current price any more.
- Supersedes the 2026-06-22 llama-3.1-405b ($3.50) and llama-3.1-8b ($0.18) rows, which opened after
  Together had already removed both models. Replaced by Wayback-backed intervals (2024-09-27 and
  2024-08-12 capture dates to the removal date). Evidence in `data/backfill/meta-llama.md`.
- Removed the llama sentinel collector: Together's model pages still display prices after removal.

## Tooling: npm package + documented JSON API - 2026-06-18

- Published the **`ai-price-index` npm package** (lib + CLI): point-in-time `priceOn` / `current` /
  `rate` lookups with the dataset bundled inline (no runtime network), reproducing the shared
  golden vectors. Built from the committed `data/ai-price-index/` artifacts via `tools/build-npm.mjs`;
  auto-published on each dataset release. MIT tooling, CC BY 4.0 data, provenance preserved per record.
- Documented the stable JSON endpoint (`current.json` / `index.json`) with permissive CORS for
  browser + script use. See the README "Use the data" section.

## v2026.06.15-f72ebe9 - 2026-06-15

- Widened coverage to 6 providers / 48 models (was 3 / 22). 52 new dated, first-party-sourced records.
- New providers: **Mistral** (11 models, mistral.ai/pricing), **xAI / Grok** (grok-4.3, grok-4.20,
  grok-build, docs.x.ai), **DeepSeek** (v4-flash, v4-pro, api-docs.deepseek.com).
- Gap-fills: **OpenAI** GPT-5.4 / 5.5 line, **Google** Gemini 3.x line, both off the live first-party
  pricing pages.
- `inferred` confidence used where the price is first-party but the effective date is not
  (mistral-medium-3.5, grok-4.20, grok-build, deepseek-v4-pro). Backfill logs added for the three new
  providers and updated for OpenAI / Google.

## v2026.06.15-10cb06a - 2026-06-15

- Added Claude **Fable 5** (`claude-fable-5`, $10 / $50), Anthropic's first public Mythos-class model.

## v2026.06.14-2e0a4ec - 2026-06-14

- Added **OpenAI (GPT)** and **Google (Gemini)** flagship price history (3 providers / 21 models).
  GPT-4 -> Turbo -> 4o (with the Aug-2024 step) -> 4.1 -> GPT-5; Gemini 1.5 / 2.0 / 2.5 lines.

## v2026.06.14-926e0f5 - 2026-06-14

- Backfilled **Claude flagship price history** (Claude 3 / 3.5 / 3.7), `archived`-confidence records
  from first-party announcements + Wayback pricing captures + the official deprecations page.

## v2026.06.14 - 2026-06-14

- First published export: the system-of-record SQLite (WAL) bitemporal store, the DB -> static
  artifact pipeline (`index.json`, `current.json`, per-model content-hashed series), and the seeded
  Anthropic flagships (Opus 4, Opus 4.5, Sonnet 4.5).

## Repository scaffold

- Schema (price record, per-model series, index), the zero-dependency validator, CI, methodology,
  contribution flow, and licensing (CC BY 4.0 data, MIT tooling).
