# Fabrication-Aware 3D Paper Guide

Use this guide for papers on generative 3D, text- or image-guided shape editing, mesh processing, and digital fabrication. Select only the evidence required by the actual claims.

## Position the Contribution

Separate three layers that are often conflated:

1. **Edit intent:** does the result express the requested semantic or geometric change?
2. **Geometry preservation:** does the method retain identity and untouched regions while producing valid local geometry?
3. **Fabrication validity:** can the resulting object be manufactured under stated process constraints?

A strong thesis identifies which layers are solved jointly and why the proposed representation, objective, constraint, or optimization makes that possible.

Define “printable” operationally. It may mean watertight and manifold, satisfy minimum feature size, remain connected, respect overhang constraints, reduce support, survive slicing, or physically print successfully. These are not interchangeable.

## Claim-Evidence Matrix

Adapt the following matrix:

| Claim | Candidate evidence | Important controls |
|---|---|---|
| Edit follows the instruction | paired qualitative results, semantic metric, preference or task study | same prompt/input, fixed selection policy |
| Untouched regions are preserved | outside-mask displacement, regional Chamfer distance, normal consistency, heatmaps | aligned meshes, declared region definition |
| Surface quality improves | close-up renders, curvature/normal diagnostics, artifact counts | identical lighting, camera, and mesh resolution |
| Geometry satisfies specified mesh-validity predicates | watertightness, manifoldness, component count, self-intersection, wall thickness | same repair policy and tolerance; do not equate proxies with physical success |
| Fabrication cost improves | overhang area, support volume, material/time estimates | same orientation, slicer, profile, scale |
| Physical validity holds | print success, dimensional error, photographs, failure analysis | printer, material, nozzle, layer height, slicer settings |
| Method generalizes | diverse categories, topologies, generation sources, edit types, held-out cases | predefined sampling and failure accounting |
| Constraints cause the gain | targeted ablations and constraint-violation visualizations | change one factor where possible |
| Method is practical | runtime, peak memory, scaling with faces/steps/resolution | same hardware and quality target |

Do not report only a global geometry metric when the claim concerns edit locality. Do not infer physical printability solely from an attractive render.

## Baselines and Fairness

Include the strongest relevant families that can address the claimed task, such as:

- direct generative or text-guided 3D editing;
- mesh deformation or geometry optimization;
- latent-space editing followed by extraction;
- unconstrained editing plus a standard mesh-repair or printability post-process;
- the proposed method without each fabrication-aware component.

Disclose adaptations required to run a baseline. Use matched initialization, prompt, resolution, compute budget, mesh post-processing, and example-selection policy when possible. If perfect matching is impossible, explain the bias and avoid categorical superiority claims.

## Recommended Figure Storyboard

1. **Teaser/task definition:** one representative edit showing semantic success, preserved identity, and a real or diagnostic fabrication outcome.
2. **Failure of prior approaches:** close-ups or cross-sections that make the fabrication defect visible.
3. **Method overview:** inputs, edit guidance, geometry/fabrication mechanism, and output.
4. **Main comparison:** diverse categories and edit types under matched views.
5. **Geometry diagnostics:** heatmaps, cross-sections, wall-thickness or self-intersection views.
6. **Ablation:** isolate each claimed mechanism.
7. **Physical validation:** printed parts and controlled fabrication settings, if physical validity is claimed.
8. **Failure cases:** thin structures, disconnected parts, severe topology changes, ambiguous prompts, or out-of-distribution shapes.

Avoid using only smooth, thick, single-component objects. Include challenging topology, thin features, cavities, multiple components, high-curvature details, and diverse source models when these are in scope.

## Experimental Reporting

Report enough detail to interpret and reproduce the result:

- source model provenance, license, category, topology, and preprocessing;
- edit prompts or targets and how they were selected;
- mesh resolution, normalization, coordinate conventions, and units;
- optimization schedules, seeds, selection rules, and failed runs;
- geometry predicates and numerical tolerances;
- slicer, printer, material, nozzle, layer height, orientation, infill, support settings, and scale for physical experiments;
- hardware, runtime, memory, and scaling.

Use identical render cameras, lighting, material, and color mapping for comparisons. When assets differ in scale or topology, explain normalization and alignment.

## Evaluation Risks

Flag these common reviewer concerns:

- **Semantic-printability tradeoff:** constraints improve validity by suppressing the requested edit.
- **Repair confound:** a post-process, rather than the proposed method, creates the reported validity.
- **Metric mismatch:** proxy metrics do not establish physical success.
- **Selection bias:** only successful models or prompts are shown.
- **Asset leakage:** evaluation shapes overlap training or tuning data.
- **Scale ambiguity:** wall thickness or tolerance is meaningless without physical units.
- **Baseline disadvantage:** competing outputs receive different repair, remeshing, or slicing settings.
- **Narrow topology:** experiments avoid the cases where fabrication awareness matters.

Address each applicable risk with a controlled experiment, transparent limitation, or narrower claim.

## Anonymity and Asset Release

Audit model repositories and dataset links carefully. Public model hubs often expose the author's username, organization, commit history, or release date. During double-blind review, use only the mechanism permitted by the exact venue-year policy. After acceptance, publish licenses, provenance, checksums, preprocessing scripts, and evaluation splits when redistribution rights allow.
