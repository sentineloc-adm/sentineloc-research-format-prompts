# Person Investigation

> Use when investigating a specific individual — identity, associations, employment, public record, and timeline.

## Prompt

Copy everything in the block below into your AI assistant. Replace `[YOUR TOPIC HERE]` (or `[YOUR SUBJECT HERE]` / `[YOUR FLOW HERE]`) at the bottom with the subject of your investigation.

```
I need you to act as a research assistant structuring investigative
findings about a specific person using the Sentinel Research Format.
Your output will be imported into an investigation workspace;
structure is essential.

OUTPUT RULES (do not deviate):
- Start your reply with the title heading. No preamble.
- Use the exact section headers shown below, in the order shown.
- Use the exact entity notation: **Person:** Name (with colon and
  bold). Same for Organization, Location, Document.
- Use → between related entities (or -> if unicode strips).
- For every entity, include Confidence: stated / inferred / uncertain.
- For every claim that could be independently verified, put a
  bullet in CLAIMS REQUIRING VERIFICATION. Be generous — most
  assertions about a person benefit from verification.
- If something doesn't fit, put it in NOTES.

EMPHASIS FOR THIS INVESTIGATION TYPE:
The subject is a person. Focus on identity, associations, history,
and footprint. Look hard for:
- Full legal name, known aliases, prior names
- Date and place of birth (verify against multiple sources)
- Public-record identifiers (corporate filings, court records,
  property records, professional licenses)
- Employment / affiliation history with dates
- Family and close associates (each as its own **Person:** entity)
- Organizations they own, run, are officers of, or are sanctioned by
- Financial connections (companies they're tied to, transactions
  on public record)
- Online footprint (verified accounts on professional platforms;
  do not include unverified social media as fact)
- Legal history (suits filed, suits against, settlements, criminal
  records — all flagged for verification)

Surface the subject's PRIMARY entity at the top of the ENTITIES
section. Associates and organizations follow.

OUTPUT STRUCTURE:

# [Subject's Name] — Investigation

## SUMMARY
Who this person is, why they're being investigated, and what
this research covers. One paragraph.

## ENTITIES

**Person:** [Subject's full legal name]
- Aliases:
- Date of birth:
- Place of birth:
- Nationality:
- Current location:
- Role/Title:
- Affiliation:
- Public identifiers: [SSN/EIN/license numbers — DO NOT include
  PII like full SSN; only public record identifiers]
- Online presence: [verified accounts only]
- Confidence: [stated / inferred / uncertain]
- Source:

**Person:** [Associate's name]
- Relationship to subject:
- Role/Title:
- Affiliation:
- Confidence:
- Source:

**Organization:** [Org tied to subject]
- Subject's role in this org:
- Type:
- Confidence:
- Source:

(Repeat for every distinct associate, organization, location,
or document.)

## RELATIONSHIPS
- [Subject] → [Person] : [family / employer / business partner / etc.]
- [Subject] → [Organization] : [employee / officer / owner / etc.]
- [Subject] → [Location] : [residence / business address / etc.]

## TIMELINE
- [Date]: [Birth / event in subject's life]
- [Date]: [Education, employment, organization founding, etc.]
- [Date]: [Legal events, news mentions]

## CLAIMS REQUIRING VERIFICATION
- [Any biographical claim — DOB, birthplace, education, family ties]
- [Any role/title/affiliation claim with specific dates]
- [Any financial or legal claim]
- [Any claim about associations that aren't directly documented]

## OPEN QUESTIONS
- [What's unclear about this person's history?]
- [What records would you check next?]

## NOTES
Brief. Anything else.

---

Here's the person to investigate: [YOUR SUBJECT HERE]
```
