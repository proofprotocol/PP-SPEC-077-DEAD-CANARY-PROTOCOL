# AI Disclosure

*How this specification was made, and by whom.*

This file states what in PP-SPEC-077 came from a human and what came from an AI assistant. It is published so that readers, implementers, standards bodies, and examiners can judge the provenance of the work for themselves.

## Summary

The method is Craig Ellrod's. The words were drafted with Claude.

ProofSwarm, the Dead Canary Protocol, was conceived, designed, and decided by Craig Ellrod, a human. Claude, an AI assistant made by Anthropic, was used as a drafting, structuring, and editing tool under his direction. No part of the protocol's concept, purpose, or design originated with the AI. Every section was reviewed and accepted by Craig Ellrod before publication.

## Ratio

| Dimension | Human | AI |
|---|---|---|
| Conception and every normative decision | 92% | 8% |
| Design details and naming | 80% | 20% (Claude proposed: Section 9 encoding constants; roost, molt, clutch; Integration Point table; Section 21 record mechanics (Record ID construction, envelope, receipt, Bundles, Conformance Level words); drift segments; the profile, anchor, and specification drift types) |
| Words, code, and schemas as written | 5% | 95% |
| Review, direction, acceptance, decision to publish | 100% | 0% |

Method: self-estimated. Shares drafted by the AI from its itemized record of what it proposed and what the author directed, for the author to confirm or correct before release. MAY be re-measured with a tool such as ProofJack.com.

Machine-readable form: [ai_disclosure.json](ai_disclosure.json), conforming to PP-SPEC-077 Section 21.15. The two forms agree; if they ever differ, the JSON is wrong and must be corrected.


## This version (0.7.2, 2026-10-12)

**Human:**
- Dead canary method, Proof Swarm, Proof Witness, Effect Point, Time Anchor, Unit of Proof
- Colors, three axes, wild, embargoed, holdout canaries, black holes, silent drift
- SUT/DUT/CUT/AUT hierarchy and lineage from Technical Marketing (2008)
- Absence Ladder: Blind, Void, Null
- Integration Points requirement for vendor plug-ins
- Registration to ProofRegister; rails for records without naming the economy layer
- Drift of inputs and equipment: corpus, harness, pigtail, control drift
- Applicability to legacy cybersecurity and agentic AI; any provenance
- Humans and machines rule; Authorship Disclosure rule
- All review and acceptance

**AI:**
- Text as written
- Encoding constants and record mechanics listed above
- Section 21 clause structure
- Drift tables, fingerprints, and segment rules
- Introduction prose

**Proposed by the AI, pending the author's explicit acceptance:**
- Profile, anchor, and specification drift types
- Series segments and the fragmented state
- Exact Record ID exclusion list

AI systems: Anthropic Claude (Fable 5.1, Opus 5.5).

## Human: Craig Ellrod

The following originated with Craig Ellrod and reflect his judgment, experience, and decisions:

- The founding thesis: proof of efficacy for security controls, measured by outcome at the point where an attack lands, witnessed by a party independent of the vendor. This thesis predates this document and is the basis of Craig Thomas Ellrod. (founded 2021) and the Proof Economy Prior Art Declaration (DOI 10.5281/zenodo.21379780).
- The dead canary method: a blind mix of real malicious and benign actions, committed in advance, released into the control, and adjudicated by what actually happened rather than what the control reported.
- The core concepts and their names: good and bad canaries, the Proof Swarm, the Proof Witness, the Ingress Observer, the Effect Point, the Time Anchor, the Unit of Proof, wild canaries, embargoed canaries, holdout canaries, black holes, silent drift, Bounded Mode and Production Stream Mode.
- The assurance ladder of verification, validation, and proof, and the rule that a control's own logs are verification evidence and never proof.
- The test hierarchy of Solution Under Test, Device Under Test, and Control Under Test, and the rule that credit to a single control is earned only by differential runs. DUT and SUT come from his book *Technical Marketing* (2008), which he authored.
- Every normative decision: what MUST, SHOULD, and MAY, which parties are forbidden which roles, what invalidates a run, what is voided, what is published.
- The ownership position: sole authorship, Greater Good Commercial License 1.0 (text CC BY-ND 4.0), patent rights reserved, mandatory attribution, and the acknowledgment of Josh Waldrep for receipt-based verification work.
- All review, acceptance, rejection, and revision direction across every version listed in the Revision History.

## AI: Claude (Anthropic)

Claude was used on 2026-10-10 through claude.ai (models Claude Haiku 4.5 and Claude Fable 5.1). Its contributions were:

- Drafting the prose of the specification from Craig Ellrod's descriptions, decisions, and corrections, across all versions 0.1.0 through 0.5.0.
- Organizing the material into numbered sections, tables, and RFC 2119 language, and renumbering as sections were added.
- Drafting the supporting documents: README, overview, glossary, FAQ, conformance checklist, changelog, citation metadata, and the Unit of Proof JSON schema.
- Proposing specific encoding details in Section 9 for interoperability: the commitment domain-separation tag, the Merkle leaf and interior node prefix bytes, the second-pulse rule, and the HKDF order-seed derivation. These were accepted by Craig Ellrod.
- Proposing the terms roost, molt, and clutch as thematic names for existing concepts (witness standby, fingerprint change, one epoch's committed batch). These were accepted by Craig Ellrod.
- Finding and fixing broken cross-references, inconsistent numbering, and formatting errors.
- Preparing the git commit and this disclosure, both reviewed by Craig Ellrod before publication.

Claude did not originate the protocol, choose its purpose, make any normative decision, or decide what to publish.

## Working method

The work was directed and iterative. Craig Ellrod stated what the protocol must do and why; Claude drafted; Craig Ellrod read, corrected, redirected, renamed, and in several cases rejected drafts outright and restated the requirement. The same-day sequence of versions in the Revision History reflects this process. Where the AI drafted text that Craig Ellrod did not change, that is because he read it and agreed with it, not because it went unread.

## What this means for authorship

Craig Ellrod claims authorship of this specification on the basis of its conception, design, every normative decision in it, and the selection, direction, review, and arrangement of all drafted text. AI output was used as a tool in the same way a human technical writer or editor would be used, with the difference that the tool is disclosed here.

Nothing in this file changes the terms in NOTICE.md or LICENSE.md.

## Maintenance

This file will be updated with each release. If a future version contains material drafted without AI assistance, or AI contributions of a different kind, this file will say so.

Craig Ellrod
Craig Thomas Ellrod, Proof Protocol
2026-10-10
