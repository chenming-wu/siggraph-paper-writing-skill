# SIGGRAPH Writing Playbook

Use this reference as nonbinding craft guidance. It synthesizes the ACM SIGGRAPH Research Career Development Committee's first-paper series and Aaron Hertzmann's *How to Write a SIGGRAPH Paper*. Current venue rules always override it.

## The Core Standard

A strong paper makes one substantial advancement easy to identify and difficult to dismiss. The writing should let a skeptical reader answer:

1. What exact problem is being solved?
2. Why is it important and technically difficult?
3. Why are prior approaches insufficient?
4. What new insight changes the situation?
5. What evidence supports each promised capability?
6. Where does the result stop applying?

Prefer a narrow claim proved well over a broad claim supported indirectly.

## Problem and Thesis

Define the task in operational terms: inputs, outputs, assumptions, constraints, and evaluation target. Explain why each simplifying assumption is reasonable or useful.

Use this thesis test:

- **Specific:** names the gap and capability.
- **Causal:** identifies the insight or mechanism, not just the system name.
- **Falsifiable:** implies evidence that could prove it wrong.
- **Bounded:** states the relevant scope.
- **Consequential:** explains why the improvement matters.

Avoid contribution lists made only of components, engineering steps, or generic statements such as “extensive experiments.”

## Narrative at Different Resolutions

The title, abstract, introduction, figures, and full paper should tell the same story at increasing resolution.

- The **title** is the phrase-level version.
- The **abstract** is the paragraph-level version.
- The **introduction** is the page-level version.
- The **figures and captions** form the visual version.
- The **body** supplies the complete reasoning and evidence.

If these versions emphasize different problems or benefits, the paper is not yet focused.

## Section Guidance

### Title

Make it descriptive enough to retrieve and memorable enough to recall. Do not expand the apparent scope merely to sound important. Write it late, after the actual contribution has stabilized.

### Abstract

Use a compact progression:

1. important problem and specific setting;
2. unresolved limitation;
3. central insight and approach;
4. main validated capability;
5. strongest concrete evidence and significance.

Replace adjectives such as “novel,” “robust,” “superior,” and “high quality” with mechanisms, numbers, or bounded observations whenever possible.

### Introduction

Build a funnel from accessible context to the exact gap. A practical paragraph sequence is:

1. importance and current capability;
2. precise failure of the status quo;
3. approach and intuition;
4. evidence preview and applications;
5. contributions and scope.

Explain why the method should work before listing implementation details. A reader should know the paper's contract by the end of the introduction.

### Related Work

Group papers by concepts or technical families rather than chronology. For each group:

1. summarize the shared idea;
2. identify what it enables;
3. identify the relevant limitation;
4. state how this paper differs.

Discuss the closest competing methods explicitly. Use comparison tables only when axes are meaningful, definitions are fair, and checkmarks do not hide nuance.

### Problem and Method

Define notation in the order it is needed. Give the reader an overview before local details, especially for multi-stage systems. Organize around ideas and dependencies, not the source-code call graph.

For every equation or algorithm block, state:

- what quantity it represents;
- why it is needed;
- how it connects to the preceding idea;
- what behavior the reader should expect.

Keep implementation details that affect reproducibility or fairness. Move incidental details out of the conceptual flow.

### Experiments and Results

Start from questions, not assets:

- Does the method achieve its main capability?
- Why does it work?
- When does it fail?
- How does it scale?
- Does it generalize?
- Is the improvement perceptually or practically meaningful?

For each experiment, name the claim, protocol, comparison, observation, and conclusion. Interpret tables instead of merely restating the largest number.

Use qualitative and quantitative evidence when they answer complementary questions. Include user studies only when human judgment is central to the claim. Include physical experiments only when real-world validity is part of the claim.

### Limitations and Conclusion

Report limitations caused by or exposed by the proposed method, with examples and likely consequences. Avoid fake limitations that are irrelevant to the stated scope. The conclusion should restate established findings, not introduce a grander paper.

## Claim-Evidence Design

Use a matrix during planning and revision:

| Claim type | Strong evidence candidates | Common weak substitute |
|---|---|---|
| Better output quality | fair baseline comparison, perceptual study, task metric | selected attractive examples |
| Better preservation | region-specific geometry metrics, overlays, heatmaps | global metric that hides local damage |
| More controllable | controlled edits, sensitivity analysis, user task | prompt anecdotes |
| More efficient | same-hardware time/memory/scaling | runtime without hardware or settings |
| More general | diverse sources/categories and held-out conditions | many samples from one family |
| Mechanism is necessary | targeted ablation and diagnostic visualization | removing several components at once |

Match wording to evidence strength. Prefer “improves X under Y” over “solves X” when evaluation is bounded.

## Figures and Captions

Plan figures while planning the argument. Give each figure a single primary message and enough labels to understand it at final publication size.

A strong caption:

1. states what the figure shows;
2. identifies the comparison or experimental condition;
3. directs attention to the relevant region;
4. states the supported takeaway;
5. defines unusual notation or color coding.

Use representative examples and disclose selection procedures where selection could bias perception. Pair failure cases with an explanation of the violated assumption or observed mechanism.

## Revision and Rebuttal

Ask cold readers outside the immediate project to read only the title, abstract, introduction, and figures. Record their inferred problem, contribution, and scope; repair mismatches.

When shortening, preserve the complete argument first. Remove repetition, tangents, and implementation trivia before removing definitions or decisive evidence.

For rebuttal:

1. split reviews into atomic concerns;
2. merge repeated concerns while retaining reviewer identifiers;
3. prioritize issues that could change the decision;
4. answer with evidence and exact clarification;
5. distinguish misunderstanding from a real paper gap;
6. commit only to feasible changes.

Use a calm question-and-answer tone. Do not argue about reviewer competence.

## Nonbinding Source Material

- [ACM SIGGRAPH RCDC: Writing Your First ACM SIGGRAPH/TOG Paper](https://research.siggraph.org/blog/guides/writing-your-first-acm-siggraph-tog-paper/)
- [RCDC First-Paper Guide Archive](https://research.siggraph.org/blog/category/guides/first-paper/)
- [Aaron Hertzmann: How to Write a SIGGRAPH Paper](https://vitalight.me/upload/2021/03/RE00-How-to-Write-a-SIGGRAPH-Paper-7e2a071d1fa64145bdba16fee093aca7.pdf)

