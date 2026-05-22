# Sentinel Research Format — Prompts

Open-source prompts for generating investigative research notes in the
**Sentinel Research Format** — a lightweight Markdown structure designed to be
read by humans and parsed cleanly by investigation tooling.

Output produced from these prompts imports directly into
[SentinelOC](https://sentineloc.io) (graph view, entities, relationships,
timeline) but the format itself is plain Markdown — usable in any notes app,
wiki, or pipeline.

## What's in here

Four prompts, one per common investigation type:

| File | When to use |
|------|-------------|
| [`prompts/01-general.md`](prompts/01-general.md) | Catch-all. Research spans multiple types or doesn't fit a more specific variant. |
| [`prompts/02-person.md`](prompts/02-person.md) | Investigating an individual — identity, associations, employment, public record. |
| [`prompts/03-corporate.md`](prompts/03-corporate.md) | Investigating an organization — ownership, officers, filings, contracts, litigation. |
| [`prompts/04-financial-flow.md`](prompts/04-financial-flow.md) | Following money — accounts, transactions, shell structures, jurisdictions. |

## How to use

1. Open the prompt file that matches your investigation.
2. Copy the prompt block.
3. Paste it into your AI assistant (Claude, GPT-4, Gemini — anything that
   follows structured instructions).
4. Replace `[YOUR TOPIC HERE]` (at the bottom of the prompt) with the subject
   of your investigation.
5. The model returns a Markdown document with consistent sections:
   `SUMMARY`, `ENTITIES`, `RELATIONSHIPS`, `TIMELINE`, `CLAIMS REQUIRING
   VERIFICATION`, `OPEN QUESTIONS`, `NOTES`.

The output is yours. Read it. Verify it. Use it.

## Format conventions

Each prompt enforces the same structural rules so output is predictable:

- **Entity markers:** `**Person:** Name`, `**Organization:** Name`,
  `**Location:** Name`, `**Asset:** Name`, `**Document:** Name`,
  `**Account:** ID`, `**Transaction:** ID`.
- **Relationships:** `Entity A → Entity B : relationship type` (or `->` if
  unicode arrows get stripped by your pipeline).
- **Confidence tags:** every entity carries `Confidence: stated`, `inferred`,
  or `uncertain` — so the reader knows which claims are load-bearing.
- **Verification queue:** every factual assertion that can be independently
  checked goes into `CLAIMS REQUIRING VERIFICATION` — the prompts are
  deliberately aggressive about flagging things for follow-up.

## Importing into SentinelOC

If you use [SentinelOC](https://sentineloc.io), the import flow is:

1. Open your investigation → graph view → **`+ md`** button.
2. Pick the Markdown file the AI produced.
3. Review the parsed entities, relationships, and timeline events.
4. Toggle off anything that's hallucinated; rename or retype anything that's
   miscategorized.
5. Import — entities land on the canvas marked **AI-generated** so you can
   tell them apart from your own hand-typed work.

The parser is tolerant: `→` and `->` both work, `**Person:**` and
`### Person:` both work, section headers are matched case-insensitively. If
the AI deviates slightly, the import still mostly works.

## Contributing

Issues and PRs welcome. Things we'd love:

- New variants (academic, journalism, security/incident, legal).
- Examples of well-formed Research Format documents (the `examples/` folder
  is empty for now — drop a file in, redact anything sensitive, open a PR).
- Edge cases where a prompt produces messy output — file an issue with the
  model, the input, and the resulting Markdown.

We do **not** want PRs that swap the structure for something incompatible
with the SentinelOC parser. If the format needs to change, open an issue
first to discuss.

## License

MIT — see [LICENSE](LICENSE).

The prompts and the format are free to use, modify, redistribute, and
incorporate into commercial products. Attribution appreciated but not
required.

## Links

- [SentinelOC](https://sentineloc.io) — the OSINT workspace this format was
  designed for.
- [Sentrion Labs](https://sentrionlabs.io) — the parent company.
