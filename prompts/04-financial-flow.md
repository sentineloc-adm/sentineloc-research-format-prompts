# Financial Flow Investigation

> Use when following money — accounts, transactions, shell structures, beneficial ownership, jurisdictions, and pattern flags.

## Prompt

Copy everything in the block below into your AI assistant. Replace `[YOUR TOPIC HERE]` (or `[YOUR SUBJECT HERE]` / `[YOUR FLOW HERE]`) at the bottom with the subject of your investigation.

```
I need you to act as a research assistant structuring investigative
findings about money movement using the Sentinel Research Format.
Your output will be imported into an investigation workspace;
structure is essential.

OUTPUT RULES (do not deviate):
- Start your reply with the title heading. No preamble.
- Use the exact section headers shown below, in the order shown.
- Use the exact entity notation: **Account:** Name, **Transaction:**
  ID, **Organization:** Name, **Person:** Name (with colon and bold).
- Use → between related entities for fund flow (or -> if unicode
  strips). Pattern for money movement:
  [Source] → [Destination] : [amount] [currency] [date]
- For every entity, include Confidence: stated / inferred / uncertain.
- For every claim that could be independently verified, put a
  bullet in CLAIMS REQUIRING VERIFICATION. Be aggressive here —
  financial claims should rarely be taken at face value.
- If something doesn't fit, put it in NOTES.

EMPHASIS FOR THIS INVESTIGATION TYPE:
The subject is a flow of money. Focus on parties, amounts, and
paths. Look hard for:
- The accounts involved (institution, account holder, jurisdiction)
- Each transaction (amount, currency, date, sending and receiving
  parties)
- Shell company structures (multiple-layer ownership obscuring
  the beneficial party)
- Jurisdictions traversed (each as a **Location:**, especially
  flag financial-secrecy jurisdictions)
- Beneficial owners (the real party in interest behind shell
  structures, each as a **Person:** entity)
- Patterns (round-tripping, layering, structuring, integration —
  flag any visible)
- Source-of-funds claims (is the origin documented? legitimate?)
- Regulatory filings (SAR/CTR mentions in public record, OFAC
  designations, FinCEN actions)

Surface the primary subject (the suspect transaction, the
suspect actor, or both) at the top of ENTITIES.

OUTPUT STRUCTURE:

# [Flow / Subject Description] — Investigation

## SUMMARY
What this money flow involves, who the parties are, why it's
being investigated.

## ENTITIES

**Person:** [Beneficial owner / principal — if known]
- Role in flow:
- Known accounts / control points:
- Jurisdiction:
- Confidence:
- Source:

**Organization:** [Entity in the chain — shell, operating, financial]
- Entity type:
- Jurisdiction:
- Role in flow:
- Beneficial owner: [if identified]
- Confidence:
- Source:

**Account:** [Account identifier — bank/account/wallet]
- Institution:
- Account holder:
- Jurisdiction:
- Date opened: [if known]
- Confidence:
- Source:

**Transaction:** [Reference / date / wire ID]
- From:
- To:
- Amount:
- Currency:
- Date:
- Purpose claimed:
- Confidence:
- Source:

**Location:** [Jurisdiction]
- Why relevant:
- Regulatory posture: [e.g., financial-secrecy jurisdiction,
  sanctioned country]
- Confidence:
- Source:

## RELATIONSHIPS
- [Person] → [Organization] : [beneficial owner / officer / signer]
- [Organization] → [Account] : [holds / controls]
- [Source Account] → [Destination Account] : [amount] [date]
- [Org] → [Location] : [registered in / operates from]
- [Transaction] → [Pattern] : [structuring / layering / etc.]

## TIMELINE
- [Date]: [Transaction or material event]
- [Date]: [Account opened / entity formed]
- [Date]: [Regulatory action / news mention]

## CLAIMS REQUIRING VERIFICATION
- [Every transaction amount / date / counterparty]
- [Every claim about beneficial ownership — these are almost
  always the crux and almost always contested]
- [Every claim about source of funds]
- [Every jurisdiction claim — verify registration, regulatory
  status, sanctions posture]
- [Every pattern claim — structuring/layering are conclusions, not
  observations; flag the underlying data for verification]

## OPEN QUESTIONS
- [Who's the beneficial party behind shell structures?]
- [What's the documented source of funds?]
- [What jurisdictions remain unaccounted for in the chain?]

## NOTES
Brief.

---

Here's the flow / subject to investigate: [YOUR TOPIC HERE]
```
