# Palette vs Codex Slide Flow and Artifacts

Palette is a fixed application pipeline. Codex slides are an agent-operated
workflow encoded as a skill.

Both broadly go:

```text
request -> plan/design -> slide code -> render -> inspect -> repair -> pptx
```

The difference is where that process lives. Palette has hard-coded stages and
stable artifact names. Codex has a skill that tells the agent how to create the
workspace, choose a visual route, write an authoring module, render, inspect,
and iterate.

OpenAI describes Codex skills as reusable packages of instructions, references,
assets, and optional scripts loaded via progressive disclosure. Plugins can
distribute those skills with apps and MCP servers. The local Codex presentation
skill uses `@oai/artifact-tool` as the required PPTX implementation path.

## Palette Flow

Palette's path is encoded in the app:

```text
POST /draft
  user request + uploads
  -> sources saved
  -> docs parsed
  -> crafter model returns editable plan text

POST /build
  plan text
  -> designer model returns deck JSON
  -> coder model returns one JS file per slide
  -> deterministic JS fixes
  -> Node/pptxgenjs runner stitches PPTX
  -> LibreOffice + pdftoppm create PDF/PNGs
  -> render-error repair
  -> geometry detector + editor repair
  -> final deck.pptx
```

Important detail: Palette talks about `plan.md`, but the backend currently
returns the plan to the UI rather than persistently writing a `plan.md` file
during `/draft`. Durable build artifacts start once `/build` calls
`generate_deck`.

Key code anchors:

- `app.py`: routes `/draft`, `/build`, `/edit`, `/retry`, previews, downloads.
- `intake.py`: request plus uploaded sources to editable plan text.
- `pipeline.py`: plan to deck JSON, per-slide JS, render, repair.
- `render.py`: stitches `output_js/*.js` into a runner and writes PPTX.
- `refine.py`: render-error repair, natural-language edits, geometry repair.
- `detector.py`: deterministic geometry facts and defect summaries.
- `session.py`: per-thread workspace/session state.

## Palette Artifacts

Palette artifacts are predictable and live under:

```text
workspace/<thread_id>/
```

Common artifacts:

```text
workspace/<thread_id>/
  session.log
  sources/<uploaded files>
  raw_designer_output.txt
  deck.json
  predictions.jsonl
  output_js/01.js
  output_js/02.js
  output_js/NN.prev.js
  _runner.js
  deck.pptx
  render_failures.json
  deck.pdf
  slide-*.png
```

Artifact roles:

- `session.log`: per-session logs and model request/response bodies.
- `sources/`: uploaded source documents.
- `raw_designer_output.txt`: raw model output before deck JSON parsing.
- `deck.json`: normalized deck-level and per-slide brief.
- `predictions.jsonl`: one row per slide with trace and output JS.
- `output_js/NN.js`: actual per-slide `pptxgenjs` source.
- `output_js/NN.prev.js`: backup made before repair, edit, or retry.
- `_runner.js`: stitched Node runner that binds helpers and evals each slide JS.
- `deck.pptx`: final PowerPoint file.
- `render_failures.json`: per-slide render failures from the runner.
- `deck.pdf`: LibreOffice-rendered PDF used for previews and geometry repair.
- `slide-*.png`: per-slide preview PNGs served by the UI.

The core distinction is that Palette keeps `deck.json` as a structured
intermediate brief, `output_js/NN.js` as the per-slide editable source, and
`render_failures.json`/`deck.pdf` as repair inputs. Geometry repair reads
`deck.pdf`, rewrites slide JS, and accepts only measurable improvements.

## Codex Slides Skill Flow

Codex is less of a fixed pipeline and more of a procedure the agent follows:

```text
user request
  -> Codex selects presentations skill
  -> reads SKILL.md and relevant references
  -> chooses route:
       existing Google Slides
       net-new Google Slides via local PPTX import
       local PowerPoint/PPTX
  -> chooses visual source:
       user template/reference deck
       explicit custom style
       default Codex Grid layout library
  -> creates scratch workspace
  -> writes an ES module under TMP_DIR
  -> uses @oai/artifact-tool to build/export PPTX
  -> renders slides to PNG/layout JSON/montage
  -> visually inspects and fixes issues
  -> writes final PPTX to requested destination
```

The local presentation skill requires a common workspace layout:

```text
WORKSPACE/
  tmp/
    slides/
    preview/
    layout/
    assets/
    qa/
```

It also says generated prose intermediates should be `.txt`, while generated
implementation code should be plain `.mjs`.

For from-scratch decks with no visual direction, Codex uses the bundled Codex
Grid layout library: 80 rendered layout previews, a registry, design tokens,
content tokens, and exact JavaScript reconstruction modules.

## Codex Artifacts for a New Deck

Codex artifacts are conventional but not as fixed as Palette's. A typical
non-template run creates:

```text
<scratch>/tmp/
  package.json
  node_modules/@oai/artifact-tool -> symlink to bundled runtime
  node_modules/lucide -> optional symlink
  source-notes.txt
  design-notes.txt / plan.txt / qa-ledger.txt
  deck.mjs or similar generated module
  assets/<generated or sourced assets>
  preview/slide-*.png
  layout/slide-*.layout.json
  qa/<checks or notes>

FINAL_PPTX
```

The exact prose file names vary by agent run. The skill fixes the workspace
contract and the required implementation API, but the agent owns the deck plan,
module structure, naming, and iteration loop.

## Codex Template-Following Artifacts

Template-following mode is much more explicit. Codex inspects every source
slide, maps each output slide to a source slide, duplicates source slides, edits
inherited elements, and runs fidelity checks.

Common artifacts:

```text
tmp/
  template-audit.txt
  template-frame-map.json
  deviation-log.txt
  source-notes.txt

  template-inspect/
    source-slides/source-slide-XX.png
    layouts/source-slide-XX.layout.json
    assets/ppt/media/<extracted media>
    template-inspect.ndjson
    template-manifest.json

  qa/template-plan-check.json
  qa/template-plan-check.txt

  template-starter.pptx
  template-starter.manifest.json
  template-starter-preview/starter-slide-XX.png
  template-starter-layout/starter-slide-XX.layout.json
  template-starter-contact-sheet.png

  qa/template-fidelity-check.json
  qa/template-fidelity-check.txt
```

Artifact roles:

- `template-audit.txt`: source structure, reusable slide types, typography,
  spacing, placeholders, brand/assets, and constraints.
- `template-frame-map.json`: output slide to source slide map plus edit targets.
- `deviation-log.txt`: intentional departures from copied source slides.
- `source-notes.txt`: content and asset provenance.
- `template-inspect.ndjson`: object-level inspection of source slides.
- `template-manifest.json`: source deck metadata, fonts, media, slide previews,
  layouts, and extracted assets.
- `template-starter.pptx`: deck created by duplicating mapped source slides.
- `template-starter-preview/`: rendered previews of the duplicated starter.
- `template-starter-layout/`: layout JSON for the duplicated starter.
- `template-starter-contact-sheet.png`: quick visual overview of the starter.
- `template-plan-check.*`: validation that the frame map is legal.
- `template-fidelity-check.*`: validation that final authoring preserved the
  template contract.

## Architectural Difference

Palette artifacts are product state. They are designed for repeatable
generation, UI previews, retry, edit, benchmarking, and model improvement.

Codex artifacts are agent workbench state. They are designed to help one Codex
run produce a good deck, inspect it, fix it, and leave enough scratch evidence
to debug or continue.

The most important architectural difference:

```text
Palette:
  model emits deck-specific JS, pipeline owns rendering/repair

Codex skill:
  agent writes authoring code, skill scripts/tools provide rendering/QA discipline
```

Palette is better as a specialized deck engine. Codex is better as a general
slide-production operator.

## Hybrid Opportunity

A strong hybrid would make a Codex skill that uses Palette's plan format or
calls Palette's pipeline, while still using Codex's artifact-tool and
template-following machinery when a user provides an existing corporate deck.

Possible split:

- Palette generates and repairs from `plan.md` when the request is net-new.
- Codex handles template-following, source collection, exact asset work, and
  final production polish.
- A Codex skill becomes a thin front door to Palette for repeatable generation.
- Palette adopts some Codex artifacts for template-following:
  `template-audit.txt`, `template-frame-map.json`, layout JSON, contact sheets,
  and explicit QA reports.

## References

- Palette routes and session artifacts: `app.py`, `session.py`
- Palette intake: `intake.py`
- Palette pipeline: `pipeline.py`
- Palette rendering: `render.py`
- Palette repair: `refine.py`, `detector.py`
- Codex presentations skill:
  `/Users/vinod/.codex/plugins/cache/openai-primary-runtime/presentations/26.623.12021/skills/presentations/SKILL.md`
- Codex template-following reference:
  `/Users/vinod/.codex/plugins/cache/openai-primary-runtime/presentations/26.623.12021/skills/presentations/references/template-following.md`
- Codex artifact-tool quickstart:
  `/Users/vinod/.codex/plugins/cache/openai-primary-runtime/presentations/26.623.12021/skills/presentations/artifact_tool/API_QUICK_START.md`
- Codex Grid layout library:
  `/Users/vinod/.codex/plugins/cache/openai-primary-runtime/presentations/26.623.12021/skills/presentations/assets/artifact-md/codex-grid-layout-library/ARTIFACT.md`
- OpenAI Codex skills:
  https://developers.openai.com/codex/skills
- OpenAI Codex slide-deck use case:
  https://developers.openai.com/codex/use-cases/generate-slide-decks
