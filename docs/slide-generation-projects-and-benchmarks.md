# Slide Generation Projects and Benchmarks

Palette sits in a fast-moving cluster: AI deck generators, slide-as-code
systems, and presentation benchmarks.

Palette's closest shape is:

```text
editable plan -> code generation into pptxgenjs -> render -> visual repair
```

Its unusual angle is the editable markdown plan plus deterministic geometry and
repair loop. The local evaluation notes already point toward density,
whitespace, defect counts, story arc, and audience-conditioned rewards.

## Closest Projects

### PPTAgent / DeepPresenter

PPTAgent and DeepPresenter are the closest academic relatives. PPTAgent uses a
two-stage, edit-based workflow: analyze reference presentations, draft an
outline, generate editing actions, and evaluate with PPTEval across Content,
Design, and Coherence.

DeepPresenter extends that line with agentic planning, rendering, and
environment-grounded reflection over rendered slides, plus a released
DeepPresenter-9B model.

Source:
https://aclanthology.org/2025.emnlp-main.728/

### AutoPresent

AutoPresent is very relevant to Palette's code-generation path. It frames slide
creation as natural-language-to-slide-program generation, introduces
SlidesBench, trains an 8B open model, and finds programmatic methods produce
editable slides better than image-only generation.

Source:
https://arxiv.org/abs/2501.00912

### PreGenie

PreGenie is similar if Palette is viewed as:

```text
agent generates slide code -> renders -> critiques -> regenerates
```

It uses Slidev Markdown code, multimodal LLMs, and an iterative
review/regeneration stage.

Source:
https://arxiv.org/abs/2505.21660

### Presenton

Presenton is the closest open-source product competitor: a self-hosted AI
presentation generator/API with BYOK/local model support, custom templates, and
PPTX/PDF export. It is more productized than Palette, but less obviously
research/evaluation-focused.

Source:
https://github.com/presenton/presenton

### Paper-to-Slides Systems

Paper2Slides, SlideGen, SlideTailor, PASS, and DOC2PPT cover
document/paper-to-slides. They matter if Palette's main use case is uploaded
reports or papers rather than generic business decks.

DOC2PPT is older but important because it released about 5,873 paired
scientific documents and decks. Newer systems add retrieval, multi-agent
planning, visual-in-the-loop refinement, personalization, or speech delivery.

Source:
https://arxiv.org/abs/2101.11796

### Slide-as-Code Foundations

These are not direct competitors, but they are useful baselines or components:

- PptxGenJS: Palette's output layer.
- Marp: Markdown-to-slides.
- Slidev: developer-oriented Markdown/HTML slides.
- reveal.js: HTML presentation framework.

Source:
https://gitbrent.github.io/PptxGenJS/

### Commercial Systems

Commercial systems to watch:

- Gamma
- Beautiful.ai
- Canva Magic Design
- Microsoft Copilot in PowerPoint
- Gemini in Slides
- NotebookLM slide decks

These are useful user-facing baselines, but they are less transparent for
model-level evaluation.

Source:
https://gamma.app/

## Benchmarks

### PresentBench

PresentBench is probably the best current real-world deck quality benchmark. It
has 238 evaluation instances with background materials and an average of 54.1
binary checklist items per instance. Its dataset card reports a leaderboard
where NotebookLM leads overall.

Source:
https://arxiv.org/abs/2603.07244

### SlidesGen-Bench

SlidesGen-Bench is attractive for Palette because it is method-agnostic: it
evaluates rendered slide outputs across Content, Aesthetics, and Editability,
and calibrates against Slides-Align1.5k human preferences. That fits Palette's
render-to-PDF/PNG loop.

Source:
https://arxiv.org/abs/2601.09487

### SlidesBench

SlidesBench, from AutoPresent, is useful for the slide-code generation
subproblem. It contains 7k training and 585 testing examples from 310 decks
across 10 domains, with reference-based and reference-free evaluation.

Source:
https://arxiv.org/abs/2501.00912

### PPTEval

PPTEval, from PPTAgent, evaluates full presentations across Content, Design, and
Coherence. It is close conceptually, but less checklist/deterministic than
PresentBench.

Source:
https://aclanthology.org/2025.emnlp-main.728/

### PPTC

PPTC is best for multi-turn PowerPoint task completion and editing, not full
creative deck quality. It has 279 multi-turn sessions and an outcome-based
PPTX-Match evaluator.

Source:
https://aclanthology.org/2024.findings-acl.514/

### PPTBench

PPTBench evaluates PowerPoint layout/design understanding over 958 PPTX files
and 4,439 samples across Detection, Understanding, Modification, and Generation.
It is useful for layout reasoning and edit-planning diagnostics.

Source:
https://arxiv.org/abs/2512.02624

### DECKBench

DECKBench targets academic slide generation and iterative editing from papers,
measuring fidelity, coherence, layout quality, and multi-turn instruction
following.

Source:
https://arxiv.org/abs/2602.13318

## Recommended Benchmark Stack for Palette

1. PresentBench for end-to-end real-world deck quality.
2. SlidesGen-Bench for rendered-output quality and comparability against image,
   code, and template systems.
3. SlidesBench for the LoRA/code-generation layer.
4. PPTC and PPTBench only if Palette's per-slide edit/retry workflow expands
   into agentic PowerPoint editing.
5. Palette-native metrics from the existing detector:
   - render success
   - repair count
   - geometry defects
   - words per slide
   - text coverage
   - whitespace
   - element count
   - source-faithfulness checks

## Bottom Line

Palette is not alone. The closest research frontier is PPTAgent/DeepPresenter
plus AutoPresent. The closest deployable open-source product is Presenton. The
most useful benchmark pair is PresentBench plus SlidesGen-Bench.
