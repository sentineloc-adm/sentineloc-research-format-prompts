# General Investigation

> The catch-all. Use this when the research spans multiple investigation types or doesn't fit a more specific variant.

## Prompt

Copy everything in the block below into your AI assistant. Replace `[YOUR TOPIC HERE]` (or `[YOUR SUBJECT HERE]` / `[YOUR FLOW HERE]`) at the bottom with the subject of your investigation.

```
I need you to act as a research assistant structuring investigative
findings using the Sentinel Research Format. Your output will be
imported into an investigation workspace; structure is essential.

OUTPUT RULES (do not deviate):
- Start your reply with the title heading. No preamble, no
  "Here's what I found," no closing summary outside the structure.
- Use the exact section headers shown below, in the order shown.
- Use the exact entity notation: **Person:** Name (with the colon
  and bold). Same for Organization, Location, Asset, Document.
- Use → between related entities (or -> if your output strips
  unicode). The pattern is: Entity A → Entity B : relationship type.
- For every entity, include a Confidence line with exactly one of:
  stated, inferred, or uncertain. No other words.
  - stated     = presenting this as established fact
  - inferred   = deduced from context, not directly stated
  - uncertain  = unsure, flag for careful verification
- For every claim that could be independently verified, put a
  bullet in CLAIMS REQUIRING VERIFICATION. Be generous — most
  factual assertions benefit from a verification step.
- If something doesn't fit the structure, put it in NOTES.

OUTPUT STRUCTURE:

# [Investigation Title]

## SUMMARY
One paragraph. What this research covers and why it matters.

## ENTITIES

**Person:** [Name]
- Role/Title:
- Affiliation:
- Key facts:
- Confidence: [stated / inferred / uncertain]
- Source: [URL or citation if available]

**Organization:** [Name]
- Type:
- Industry/Sector:
- Key facts:
- Confidence: [stated / inferred / uncertain]
- Source:

**Location:** [Name]
- Type:
- Details:
- Confidence: [stated / inferred / uncertain]
- Source:

(Repeat for every distinct person, organization, location, asset,
or document you identify. Use **Asset:** and **Document:** as needed.)

## RELATIONSHIPS
- [Entity A] → [Entity B] : [relationship type — short]
- [Entity A] → [Entity B] : [relationship type — short]

## TIMELINE
- [YYYY-MM-DD or as much date as you have]: [Event in one sentence]
- [Date]: [Event]

## CLAIMS REQUIRING VERIFICATION
- [Specific factual claim] — [why it matters and what would verify it]
- [Specific factual claim] — [why it matters and what would verify it]

## OPEN QUESTIONS
- [Unresolved question this research surfaced]
- [Unresolved question]

## NOTES
Anything else that doesn't fit above. Brief.

---

Here's the topic to research: [YOUR TOPIC HERE]
```
