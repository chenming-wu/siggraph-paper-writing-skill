---
name: siggraph-paper-writing
description: Plan, draft, revise, and audit ACM SIGGRAPH or SIGGRAPH Asia technical papers. Use for venue-aware paper strategy, thesis and contribution design, outlines, abstracts, introductions, related work, methods, experiments, limitations, figure storyboards, captions, claim-evidence audits, rebuttals, anonymity checks, or fabrication-aware 3D editing papers.
---

# SIGGRAPH Paper Writing

Turn research into a precise, evidence-backed graphics paper whose claims, figures, experiments, and submission format tell one coherent story.

## Route the Request

Identify the requested mode before writing:

- **Strategy:** sharpen the problem, thesis, scope, contribution, and target track.
- **Outline:** design the argument, sections, figures, and evidence plan.
- **Draft:** write a section from supplied facts and results.
- **Revision:** improve logic, precision, compression, and reviewer readability without changing the scientific meaning.
- **Audit:** inspect claims, evidence, novelty, fairness, reproducibility, anonymity, and current venue compliance.
- **Rebuttal:** turn reviews into prioritized concerns and concise, evidence-based responses.

If the request is substantial, read [references/writing-playbook.md](references/writing-playbook.md). Also read:

- [references/compliance-and-sources.md](references/compliance-and-sources.md) for submission, anonymity, policy, or final-readiness work.
- [references/fabrication-aware-3d.md](references/fabrication-aware-3d.md) for 3D editing, generative 3D, geometry processing, or digital fabrication papers.

## Establish Ground Truth

Collect or infer, while labeling inferences:

1. Target venue, year, and track.
2. Research problem, input, output, assumptions, and excluded scope.
3. Closest prior work and the specific gap.
4. Proposed insight and mechanism.
5. Available evidence, including negative results.
6. Current writing stage and desired deliverable.

Ask only for missing information that would materially change the output. Otherwise proceed with explicit placeholders such as `[DATASET]`, `[METRIC]`, or `[RESULT]`.

Never invent citations, experiments, statistics, user-study outcomes, implementation details, or comparative results. Mark unsupported claims as hypotheses or evidence gaps.

## Run the Compliance Gate

For any venue-specific or submission-ready task:

1. Browse the official page for the exact venue, year, and track.
2. Check the call for papers, FAQ, anonymity policy, reviewer instructions, ACM author requirements, and current template instructions.
3. Record source URLs and access date in working notes.
4. Separate:
   - **Binding current rules** from official venue/ACM sources.
   - **Nonbinding writing advice** from tutorials, committee guides, and historical material.
5. Do not generalize a page limit, track structure, disclosure rule, or supplementary-material policy from another year.

Mark every consequential compliance statement as `VERIFIED`, `UNVERIFIED`, or `HISTORICAL`. Never certify compliance from an unavailable or previous-year source.

Explicitly flag identifiable repositories, project pages, filenames, PDF metadata, acknowledgments, institutional clues, or supplementary files that may compromise double-blind review. Treat a public repository under an author's identity as identifiable even when the paper does not name the author.

## Build the Paper's Argument

Draft a one-sentence thesis:

> Existing approaches struggle with **[specific gap]**. We introduce **[core insight or mechanism]**, which enables **[measurable capability]** under **[scope or assumptions]**, as supported by **[decisive evidence]**.

Reject theses that are only component lists or broad aspirations.

Express each contribution as **change + benefit + evidence**, not as “we implement module A.” During planning, label unsupported items as **candidate contributions** with explicit evidence requirements. In a submission-ready draft, keep only contributions that are both novel and supported.

Create a claim-evidence matrix before polishing prose:

| Claim | Importance | Required evidence | Available evidence | Gap/action | Paper location |
|---|---:|---|---|---|---|
| [claim] | central/supporting | [comparison, ablation, theorem, study, etc.] | [result] | [missing work] | [figure/table/section] |

Downgrade, narrow, or remove any claim whose evidence cannot support its wording.

## Design the Visual Story First

Storyboard the paper with provisional figures and standalone captions. Aim for a reader to recover the main story from the title, teaser, figures, captions, and section headings.

Give each figure one primary job:

- define the task or expose the prior limitation;
- explain the core mechanism;
- compare against meaningful baselines;
- isolate causal components;
- demonstrate generalization, efficiency, or physical validity;
- disclose failures and boundaries.

Use representative, diverse examples. Never imply generality with cherry-picked successes. Make captions state where to look and what conclusion the visual supports.

## Draft by Section

Use the conventional structure only as a safe default, not a rule.

- **Title:** memorable, searchable, and scope-accurate.
- **Abstract:** problem, gap, insight, concrete method, strongest evidence, and bounded significance. Avoid citations and undefined jargon where possible.
- **Introduction:** importance; precise difficulty; closest prior insufficiency; approach and why it should work; contributions; evidence preview; honest scope.
- **Related Work:** synthesize roughly 2–4 conceptual groups, contrast each with the paper, and treat the closest competitors directly.
- **Problem/Method:** define input, output, assumptions, notation, and objective before details; give an overview; explain ideas rather than source-code order; connect equations to intuition.
- **Experiments/Results:** organize around claims rather than asset lists; describe setup, baselines, metrics, qualitative evidence, ablations, efficiency, generalization, failures, and limitations.
- **Conclusion:** state what was established, under what conditions, and what remains unresolved. Do not add unsupported claims.

When drafting from scratch, a useful nonbinding order is technical body and results, then introduction, abstract, and title.

## Audit the Evidence

For every central claim, ask:

1. Is the comparison against the strongest relevant and feasible baseline?
2. Are settings, inputs, budgets, and post-processing fair and disclosed?
3. Does the metric measure the claimed property rather than a proxy with an unspoken gap?
4. Are qualitative examples representative and paired with interpretable views?
5. Does an ablation isolate the proposed causal mechanism?
6. Are runtime, memory, scaling, robustness, and reproducibility reported where relevant?
7. Are failure cases and limitations concrete, method-caused, and useful?
8. Could a skeptical reviewer reproduce the logical path from claim to evidence?

Do not demand a universal checklist. State-of-the-art scores, user studies, proofs, or physical fabrication are required only when the paper's claims make them necessary.

## Revise in Separate Passes

Use four passes:

1. **Scientific validity:** identify unsupported, overstated, circular, or unfair claims.
2. **Narrative:** align title, abstract, introduction, figures, results, and conclusion around one thesis.
3. **Cold-reader clarity:** define terms, remove logical jumps, and test captions independently.
4. **Compression and style:** remove repetition, noun piles, vague adjectives, unnecessary notation, and implementation trivia.

Preserve technical meaning when rewriting. If a sentence is scientifically ambiguous, surface the ambiguity instead of silently choosing an interpretation.

## Produce the Requested Deliverable

For planning or review, return the most decision-useful artifacts first:

1. thesis and scope;
2. contribution list;
3. claim-evidence matrix;
4. figure storyboard or section outline;
5. highest-risk gaps and concrete actions;
6. compliance warnings, clearly separated from writing advice.

For prose requests, provide publication-ready English plus a short note listing unresolved placeholders or evidence risks. For audits, cite the exact passage being criticized and propose a repair. For rebuttals, prioritize shared or decision-critical concerns, answer calmly with existing evidence, and never promise work that cannot be completed.

## Final Checks

Before calling a paper or section ready:

- Ensure the thesis is identical in substance across title, abstract, introduction, figures, results, and conclusion.
- Ensure every major claim has visible evidence and every major experiment answers a stated question.
- Ensure novelty language matches the closest prior work.
- Ensure limitations do not contradict the claimed scope.
- Ensure citations and factual statements are verifiable.
- Re-run the exact venue-year-track compliance and anonymity checks.
