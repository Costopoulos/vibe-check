# Vibe Check

The home for a company's brand that every AI agent reads before making anything public. It builds itself from the brand's sources, learns taste from what the team says, and checks agents' work against it.

## The brand home

**Brand**:
A company whose identity Vibe Check holds (e.g. Arbio, telli, Qontext).
_Avoid_: Tenant, workspace, account

**Brand home**:
The complete, versioned set of files describing one Brand: identity, voice, direction, references, exemplary work, skills and assets.
_Avoid_: Brand repo, brand book, context repository, brand kit

**File**:
One Markdown document in a Brand home, starting with guidance on how agents should use it.
_Avoid_: Doc, page, note

**Version**:
One immutable snapshot of a File. A File's current content is its latest Version.
_Avoid_: Revision, commit

**Rule**:
A single, sourced statement of how the Brand does or doesn't do something (e.g. "Never show guests' faces").
_Avoid_: Guideline, constraint, policy

**Source**:
Where a Rule or Asset came from: a website page, a social post, a brand book, a Slack message, a Reference or a named human.
_Avoid_: Origin, provenance (except for asset metadata)

**Confidence**:
How sure Vibe Check is that a Rule reflects an intentional brand choice rather than an accident.
_Avoid_: Certainty, score

**Conflict**:
Two Sources that disagree about the same Rule, which only a human can settle.
_Avoid_: Inconsistency, clash

**Asset**:
A real brand artefact (logo, font, photo, exemplary post) that Files point to by path.
_Avoid_: Media, resource

**Reference**:
Something outside the Brand that it borrows from (a brand, post, book, film or philosophy), with a weight, a scope, and what to borrow and avoid.
_Avoid_: Inspiration, moodboard, competitor

**Exemplary work**:
Approved output the Brand considers on-brand, kept so later agents don't undo it.
_Avoid_: Examples, portfolio

## Taste changes

**Proposal**:
A suggested change to one or more Rules, with its trigger and Source, waiting for a human's yes or no.
_Avoid_: Diff, suggestion, PR

**Change review**:
The human decision (yes, edit, no) on a Proposal. Yes applies it immediately.
_Avoid_: Approval flow, moderation

**Curator**:
The agent that turns what people say or decide into Proposals.
_Avoid_: Maintainer, update agent

## Brand in action

**Client agent**:
Any outside agent (Claude, Cursor, n8n) that reads the Brand home to make content. It is the creator, not Vibe Check.
_Avoid_: Consumer, integration, bot

**Skill**:
A Brand-specific Agent Skill telling a Client agent how this Brand does one channel (e.g. `arbio-tiktok`), generated from the Rules.
_Avoid_: Channel guide, playbook, template

**Creation skill**:
A generic, third-party skill a Client agent uses to make a format (e.g. Remotion for video). It knows the format, not the Brand.
_Avoid_: Skill (unqualified)

**brand-police**:
The checker that scores a Client agent's output against the Brand and returns concrete fixes, each tied to the Rule it comes from.
_Avoid_: Checker, linter, red pen, validator

**Verdict**:
brand-police's outcome for one output: pass, needs human, or fail.
_Avoid_: Result, grade

**Retrieval log**:
The record of what each Client agent read and how its outputs scored.
_Avoid_: Read log, audit log, analytics
