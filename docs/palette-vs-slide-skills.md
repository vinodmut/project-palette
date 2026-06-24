# Palette vs Claude and Codex Slide Skills

Palette is closer to a deck-generation product and research system. Claude and
Codex slide skills are closer to agent playbooks for making or editing a deck on
demand.

## Main Difference

Palette owns the whole workflow:

```text
request/reference docs -> editable plan.md -> specialized LoRA generates
per-slide JS -> render -> PDF/PNG preview -> detector/repair loop ->
downloadable PPTX
```

That workflow is built into the app and pipeline.

Codex and Claude skills do not usually define a persistent product workflow. A
skill is a reusable instruction bundle with scripts and resources that the agent
loads when relevant.

## Codex Slides Skill

Codex's slide workflow is probably the closest operational competitor to
Palette. The Codex presentations skill can create and edit PPTX decks, generate
visuals, render slides, check for overflow and overlap, and follow templates.

The local Codex presentation skill is more rigorous than a simple prompt
wrapper: it mandates render-and-inspect QA, overlap fixing, template-following
mode, and `@oai/artifact-tool` for PPTX generation rather than `python-pptx` or
ad hoc output.

Relative to Palette:

- Codex skill wins for ad hoc production work.
- Codex skill wins for editing existing decks.
- Codex skill wins for template following.
- Codex skill wins for Google Slides-targeted output.
- Codex skill wins for opportunistic use of external tools and assets.
- Palette wins for repeatable app UX.
- Palette wins for a controlled deck-plan intermediate representation.
- Palette wins for specialized model behavior.
- Palette wins for per-slide retry/edit loops.
- Palette wins for a benchmarkable generation pipeline.

In short: Palette is model/product infrastructure; the Codex skill is an agent
workflow.

## Claude Slides Skill

Claude has both Agent Skills and a Claude for PowerPoint add-in. Claude Skills
are portable instruction bundles that can include scripts and resources. Claude
for PowerPoint is more end-user-native: it lives inside PowerPoint, can build
decks, edit specific slides without regenerating everything, convert bullets
into diagrams or native charts, pull connector context, and preserve template
compliance.

Relative to Palette:

- Claude for PowerPoint wins for in-PowerPoint human workflow.
- Claude for PowerPoint wins for pinpoint edits.
- Claude for PowerPoint wins for template-preserving corporate slide work.
- Claude's PPTX skill wins for general document-agent portability across Claude
  surfaces.
- Palette wins when the goal is a custom deck-generation engine that can be
  fine-tuned, instrumented, benchmarked, and improved systematically.

## Strategic Take

Palette should not try to be only "a skill." It should be the specialized
engine behind a skill.

Useful framing:

- Palette app: interactive deck lab and internal product.
- Palette pipeline: controllable generation backend.
- Codex/Claude skill: thin front door that calls Palette or follows Palette's
  plan format.
- Benchmarks: run Palette against Codex/Claude skills on the same prompts and
  reference decks.

The moat is not "can create slides." Skills already do that. Palette's moat is
editable planning, specialized generation, deterministic visual QA, repair, and
a measurable improvement loop.

## References

- Palette workflow: `README.md`
- Palette quality-measurement plan:
  `docs/audience-aware-finetuning.md`
- Local Codex presentations skill:
  `/Users/vinod/.codex/plugins/cache/openai-primary-runtime/presentations/26.623.12021/skills/presentations/SKILL.md`
- OpenAI Codex skills:
  https://developers.openai.com/codex/skills
- OpenAI Codex slide-deck use case:
  https://developers.openai.com/codex/use-cases/generate-slide-decks
- Anthropic Claude Skills:
  https://claude.com/blog/skills
- Claude for PowerPoint:
  https://claude.com/docs/office-agents/powerpoint
