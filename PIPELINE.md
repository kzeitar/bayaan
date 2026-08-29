# Technical Article Writing Pipeline

A ten-stage pipeline for turning an idea into a published, code-verified technical article. Assembled from existing, cited methodologies: the classical prewrite→draft→revise→edit→publish writing process, Diátaxis, docs-as-code review practice, the professional editing sequence (developmental → line → copy → proofread), and current practice on ordering fact-checks before style polish. None of it is invented from scratch. See [Sources](#sources).

## Contents

- [Pipeline at a glance](#pipeline-at-a-glance)
- [The stages](#the-stages)
- [Design principles](#design-principles)
- [Tooling](#tooling)
- [Contributing](#contributing)
- [Sources](#sources)

## Pipeline at a glance

```mermaid
flowchart TD
    S1["1. Brainstorm & scope"] --> S2["2. Research & outline"]
    S2 --> S3["3. Experiment\nverify code, then clean it"]
    S3 --> S4["4. Draft"]
    S4 --> S5["5. Fact-check"]
    S5 --> S6["6. Revise\ndevelopmental -> line"]
    S6 --> S7["7. Unslop\nhumanize prose"]
    S7 --> S8["8. Discernment check"]
    S8 --> S9["9. Copyedit & proofread"]
    S9 --> S10["10. Publish & maintain"]

    S6 -. structural rework .-> S4
    S4 -. missing source found .-> S2
    S10 -. underlying code/product changes .-> S3

    classDef stage fill:#1f2937,color:#fff,stroke:#4b5563;
    class S1,S2,S3,S4,S5,S6,S7,S8,S9,S10 stage;
```

The forward path is the default. Dotted arrows are the realistic exceptions: a structural revise can send a section back to drafting, drafting can surface a research gap, and publishing isn't the end. A changed dependency or API sends you back to re-verify the code.

## The stages

### 1. Brainstorm & scope
Decide what the article actually is before writing a word: audience, purpose, and which Diátaxis quadrant it lives in (tutorial / how-to / reference / explanation). Mixing quadrants in one doc is the most common structural mistake Diátaxis exists to prevent. Equivalent to "prewriting" in the classical model and "discover" in GOV.UK's content-design process. The audience/purpose/quadrant decision itself stays a human call; `product-brainstorming` (see [Tooling](#tooling)) is there to stress-test a raw idea beforehand, not to make the decision for you.

### 2. Research & outline
Gather source material, verify prerequisites, produce a section outline. Maps to doc-coauthoring's "Context Gathering" stage and the "research & information gathering" step in the standard technical-writing breakdown.

### 3. Experiment: verify the code, then write about it
Before drafting prose around any code example, run it and confirm the output, then clean it up. Docs-as-code practice treats code and docs as coupled artifacts that drift the moment one changes without the other; verifying first avoids writing convincing prose around code that doesn't work.
1. **Verify.** Restate the snippet's claimed behavior falsifiably, capture baseline and treatment output, diff them, and return VERIFIED, NOT VERIFIED, or INCONCLUSIVE.
2. **Clean.** Strip AI-generated code slop (unnecessary comments, out-of-place defensive checks, `any`-casts, needless nesting) from the verified snippet before it goes into the article.

### 4. Draft
Write section by section: brainstorm → curate → draft → refine per section, not front-to-back in one pass. Maps to doc-coauthoring's "Refinement & Structure" stage. Apply the style guide (Google Developer Documentation Style Guide layered with Diátaxis structure) while drafting, not as an afterthought. Deciding style questions ad hoc mid-review is where most style-guide value is lost.

### 5. Fact-check: before any style or voice pass
Separate, dedicated pass: extract claims, categorize them (verifiable-hard/soft, attribution, inference, opinion-as-fact), verify each against a source, assign confidence. Must happen before stage 7 (unslop/humanize). Polishing voice before fact-checking risks spending time perfecting a paragraph built on a fabricated claim.

### 6. Revise: developmental, then line
Two separate passes, broad to fine, same rule professional book editors won't skip: developmental first (structure, argument order, whether a section should exist at all), then line (sentence-level clarity, flow, tone). Never merge these: line-level polish on a section that gets cut in developmental is wasted work. Also run doc-coauthoring's "Reader Testing": have a fresh, context-free instance read the draft cold and report where it got confused.

### 7. Unslop: humanize
Now that facts are verified and structure is settled, strip AI writing tells: uniform sentence rhythm, hedge-padding, stock transitions. Vary sentence length, and keep every number, quote, and citation exactly as verified in stage 5. Humanizing must not touch facts, only surface style.

### 8. Discernment check
Append 2-3 targeted follow-up questions prompting the author to double-check specific claims or reasoning before treating the draft as final. A last catch for anything stages 5-7 missed, not a replacement for them.

### 9. Copyedit & proofread
Two more separate, fine-grained passes: copyedit (grammar, punctuation, terminology consistency against the style guide) then proofread on the final laid-out version (typos, broken links, formatting). Proofreading is the cheapest stage and the one nothing should ship without, precisely because it comes dead last.

### 10. Publish & maintain
Publish through review, not directly: docs-as-code practice runs documentation through the same PR-review-then-merge flow as code, so changes are tracked and reviewable. After publish, treat the article as maintained, not finished. Revisit when the underlying code or product changes, a step classical writing-process models (built for one-shot essays) don't have and technical-writing-specific breakdowns add explicitly.

## Design principles

- **Fact-check before unslop (5 → 7).** Verifying a sentence is pointless if humanizing later rewrites it; verifying after humanizing risks the rewrite silently changing a number or claim.
- **Developmental before line before copy before proofread (6 → 9).** Each stage assumes the one before it is settled. Copyediting a paragraph that developmental editing would delete is wasted work.
- **Experiment before draft (3 → 4).** Writing confident prose around unverified code produces exactly the "plausible fabrication" failure fact-checking exists to catch later. Cheaper not to create it.
- **The pipeline is a loop-back graph, not a checklist.** Any stage can fail and send the article backward (see diagram); treating it as a one-pass list of boxes to tick is how broken drafts ship.

## Tooling

Skill availability drifts. Repos rename or remove skills over time (this table already reflects one such case). Re-verify a skill still exists under a given name before depending on it; don't take this table as permanently accurate.

When a stage lists more than one skill, don't assume row order is invocation order: the Status column states each skill's specific role within the stage and, where it matters, the order to invoke them in.

| Stage | Skill | Source | Status |
|---|---|---|---|
| 1 | `product-brainstorming` | `anthropics/knowledge-work-plugins` | Installed. Invoke first. PM-flavored (problem exploration, divergent ideation, assumption-testing) but the mechanics transfer: use it to probe a raw idea before committing to audience, purpose, and Diátaxis quadrant, which remain a human decision it only informs |
| 1, 2 | `last30days` | `mvanhorn/last30days-skill` | Installed. Stage 1: invoke second, optionally, to check a candidate topic is still current before finalizing scope. Stage 2: also used for grounding research in live discourse. Pulls what people are currently saying about a topic across Reddit, X, YouTube, HN, GitHub, and the web |
| 2, 4, 6 | `doc-coauthoring` | `anthropics/skills` | Installed |
| 1, 4, 9 | `technical-writing` | `cursor/plugins` | Installed. Stage 1: invoke last, as the reference for classifying the Diátaxis quadrant (its first layer is literally "what kind of document is this"), not as a separate brainstorming step. `disable-model-invocation: true` in its frontmatter: it never auto-triggers on relevance, only explicit invocation works |
| 3 | `verify-this` | `cursor/plugins` | Installed |
| 3 | `deslop` | `cursor/plugins` | Installed |
| 5 | `blog-factcheck` | `agricidaniel/claude-blog` | Installed. Extracts load-bearing claims, verifies cited URLs (SSRF-safe fetch, T1-T5 source tiering, echo-cluster detection), scores confidence |
| 7 | `unslop` | `cursor/plugins` | Installed |
| 8 | `discernment-nudge` | `anthropics/skills` | Installed |
| 9 | n/a | n/a | Proofread is manual |

## Contributing

This pipeline is meant to be argued with, not treated as fixed doctrine. If you change a stage:
- Cite the methodology or source the change is grounded in. This document doesn't invent stages, and additions should hold to the same bar.
- If you add a stage or reorder existing ones, update the [diagram](#pipeline-at-a-glance) and the [design principles](#design-principles) rationale in the same change. A stage without a stated reason for its position is a checklist item waiting to be cut.
- If you add or remove tooling, update the [Tooling](#tooling) table and re-verify the skill still exists under that name at the source repo before listing it as installed.

## Sources

- [A Complete Guide to the Technical Writing Process](https://document360.com/blog/technical-writing-process/): 7-stage technical-writing-specific breakdown (adds maintenance).
- [Writing process: planning, drafting, revising, editing, publishing](https://www.ebsco.com/research-starters/literature-and-writing/writing-process-planning-drafting-revising-editing): classical 5-stage model.
- [Google developer documentation style guide](https://developers.google.com/style) and [Google technical writing courses](https://developers.google.com/tech-writing/resources): draft/edit-iteratively workflow, style-guide-as-reference practice.
- [Diátaxis](https://diataxis.fr/): quadrant-based scoping, "use as a guide not a rigid plan."
- [GOV.UK Service Manual, agile delivery phases](https://www.gov.uk/service-manual/agile-delivery/how-the-alpha-phase-works): discover/alpha/beta/live framing for iterative content.
- [Types of book editing explained](https://www.ka-writing.com/the-different-types-of-book-editing/), [Developmental, Line, Copy, Proofreading differences](https://bubblecow.com/blog/book-editing/book-editors/developmental-line-copy-and-proofreading-what-s-the-difference/): non-negotiable broad-to-fine editing sequence.
- [Write the Docs, Docs as Code](https://www.writethedocs.org/guide/docs-as-code/): plan/draft/review/publish, PR-based review for documentation.
- 2026 AI-content-editing sources on fact-check-before-humanize ordering and preserving facts through style passes (aggregated search, no single canonical source).
