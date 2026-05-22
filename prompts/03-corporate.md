# Corporate Investigation

> Use when investigating an organization — ownership, officers, filings, contracts, litigation, and material relationships.

## Prompt

Copy everything in the block below into your AI assistant. Replace `[YOUR TOPIC HERE]` (or `[YOUR SUBJECT HERE]` / `[YOUR FLOW HERE]`) at the bottom with the subject of your investigation.

```
I need you to act as a research assistant structuring investigative
findings about a specific organization using the Sentinel Research
Format. Your output will be imported into an investigation
workspace; structure is essential.

OUTPUT RULES (do not deviate):
- Start your reply with the title heading. No preamble.
- Use the exact section headers shown below, in the order shown.
- Use the exact entity notation: **Organization:** Name (with colon
  and bold). Same for Person, Location, Document.
- Use → between related entities (or -> if unicode strips).
- For every entity, include Confidence: stated / inferred / uncertain.
- For every claim that could be independently verified, put a
  bullet in CLAIMS REQUIRING VERIFICATION. Be generous — corporate
  claims have official records that almost always warrant a check.
- If something doesn't fit, put it in NOTES.

EMPHASIS FOR THIS INVESTIGATION TYPE:
The subject is an organization. Focus on structure, control, and
official record. Look hard for:
- Legal name, DBAs, prior names, state of incorporation
- Entity type (LLC, C-corp, nonprofit, foreign entity, etc.)
- Registration details (state filings, EIN, registered agent)
- Ownership chain (parent companies, subsidiaries, beneficial owners)
- Officers and directors (each as its own **Person:** entity)
- Regulatory filings (SEC EDGAR for public cos, state Secretary
  of State for private, IRS Form 990 for nonprofits)
- Government contracts (USA Spending, federal/state procurement)
- Litigation history (PACER, state court records)
- Sanctions / regulatory actions (OFAC, FINRA, SEC enforcement)
- Material related entities (subsidiaries, JV partners, vendors
  with substantial contracts)

Surface the subject organization at the top of the ENTITIES
section. Officers and related entities follow.

OUTPUT STRUCTURE:

# [Organization Name] — Investigation

## SUMMARY
What this organization does, why it's being investigated, and what
this research covers.

## ENTITIES

**Organization:** [Legal name]
- DBAs / prior names:
- Entity type:
- State of incorporation:
- Registration date:
- Registered agent:
- EIN: [if public]
- Headquarters address:
- Industry / NAICS:
- Public/private:
- Parent company: [if any]
- Confidence: [stated / inferred / uncertain]
- Source: [SEC filing URL, state SoS URL, etc.]

**Person:** [Officer/director name]
- Role in subject org:
- Tenure:
- Other affiliations:
- Confidence:
- Source:

**Organization:** [Subsidiary / related entity]
- Relationship to subject:
- Confidence:
- Source:

(Repeat for every distinct officer, director, subsidiary, parent,
beneficial owner, or material related entity.)

## RELATIONSHIPS
- [Subject Org] ← [Parent Org] : owns
- [Subject Org] → [Subsidiary] : owns
- [Officer] → [Subject Org] : [CEO / director / etc., dates]
- [Subject Org] → [Other Org] : [JV / vendor / customer / etc.]
- [Subject Org] → [Regulator] : [filing / enforcement action]

## TIMELINE
- [Date]: Incorporation
- [Date]: Material filing / acquisition / IPO / etc.
- [Date]: Regulatory action / litigation
- [Date]: Officer changes

## CLAIMS REQUIRING VERIFICATION
- [Ownership claim — check state SoS, SEC, OpenCorporates]
- [Officer/director claim with specific dates]
- [Any government contract claim — check USASpending.gov]
- [Any litigation or regulatory-action claim — check PACER, SEC,
  state court records]
- [Financial claim — check 10-K, 10-Q, audited statements]

## OPEN QUESTIONS
- [What's unclear about the ownership structure?]
- [What filings would you check next?]
- [What beneficial-ownership questions remain?]

## NOTES
Brief.

---

Here's the organization to investigate: [YOUR SUBJECT HERE]
```
