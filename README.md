# SIGGRAPH Paper Writing Skill

An English-language Codex skill for planning, drafting, revising, and auditing ACM SIGGRAPH and SIGGRAPH Asia technical papers.

The skill helps turn graphics research into a focused, evidence-backed paper while keeping scientific claims, experiments, figures, and venue requirements aligned. It includes dedicated guidance for fabrication-aware 3D generation and mesh editing.

> [!IMPORTANT]
> Submission requirements change by venue, year, and track. This skill instructs Codex to verify current official sources before treating page limits, anonymity rules, supplementary-material policies, or disclosure requirements as binding.

## Features

- Develop a precise thesis, scope, and contribution statements.
- Build claim–evidence matrices and experiment plans.
- Design section outlines, figure storyboards, and standalone captions.
- Draft and revise titles, abstracts, introductions, related work, methods, results, limitations, and rebuttals.
- Audit novelty, evidence strength, baseline fairness, reproducibility, and overclaiming.
- Separate current official rules from reviewer guidance and nonbinding writing advice.
- Check double-blind anonymity risks in repositories, model hubs, project pages, metadata, videos, and supplements.
- Plan evaluation for semantic edit fidelity, local geometry preservation, mesh validity, fabrication cost, and physical printing.

## Repository Structure

```text
siggraph-paper-writing-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── compliance-and-sources.md
    ├── fabrication-aware-3d.md
    └── writing-playbook.md
```

- `SKILL.md` defines the main workflow and routing rules.
- `references/writing-playbook.md` contains nonbinding paper-writing guidance.
- `references/compliance-and-sources.md` defines the venue-year-track compliance process and official starting sources.
- `references/fabrication-aware-3d.md` provides evaluation guidance for 3D editing and digital fabrication research.
- `agents/openai.yaml` supplies the Codex interface metadata.

## Installation

Clone the repository into your personal Codex skills directory:

```bash
git clone https://github.com/chenming-wu/siggraph-paper-writing-skill.git \
  ~/.codex/skills/siggraph-paper-writing
```

If the repository is already cloned elsewhere, copy or link the directory to:

```text
~/.codex/skills/siggraph-paper-writing
```

Start a new Codex session if the skill is not immediately discovered.

## Usage

Invoke the skill explicitly with `$siggraph-paper-writing`.

```text
Use $siggraph-paper-writing to design the thesis, contribution statements,
claim-evidence matrix, experiment plan, and figure storyboard for my
fabrication-aware text-guided 3D mesh editing paper.
```

Additional examples:

```text
Use $siggraph-paper-writing to rewrite this introduction while preserving
the scientific scope and marking every unsupported claim.
```

```text
Use $siggraph-paper-writing to audit this anonymous SIGGRAPH submission for
evidence gaps, repository identity leaks, and current venue compliance.
```

```text
Use $siggraph-paper-writing to convert these reviewer comments into a
prioritized, factual rebuttal plan.
```

## Design Principles

The skill follows four principles:

1. Never invent citations, experiments, measurements, or comparative results.
2. Match every central claim to direct evidence or narrow the claim.
3. Treat figures and captions as part of the paper's argument, not decoration.
4. Verify submission rules from official pages for the exact venue, year, and track.

Its writing guidance draws on the ACM SIGGRAPH Research Career Development Committee's first-paper series and Aaron Hertzmann's *How to Write a SIGGRAPH Paper*. These are treated as nonbinding craft advice rather than submission policy.

## Contributor

- Chenimng Wu <wcm15@mails.tsinghua.edu.cn>

