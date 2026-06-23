# Audience-aware deck generation — fine-tuning & quality-measurement plan

Working notes for fine-tuning Palette to generate **different kinds of slide
decks depending on the audience**, with an RL approach that needs a way to
*measure* deck quality (storytelling, emotional resonance, visual density).

Status: design sketch, not yet implemented. Pick up at "Pragmatic staged path".

## The three target archetypes

1. **Document / read-offline** — detailed, dense, meant to be read without a
   presenter. High content per slide is *good* here.
2. **Keynote** — high-level, minimal content, visually easy to consume. Low
   content per slide, big hero elements, lots of whitespace.
3. **Persuasive / storytelling** — meant to convince. Narrative arc matters.
   Target structure: **Nancy Duarte's *Resonate* sparkline** (oscillation
   between "what is" and "what could be", building to a call-to-action and a
   "new bliss" close).

## Core reframe

### 1. The reward is *archetype-conditioned*, not three separate rewards
The same raw metric means opposite things per archetype (80 words/slide is good
for a document, bad for a keynote). So: **one metric vector + archetype-specific
target bands**. The audience tag conditions both generation and the reward
weights/targets.

### 2. The three qualities live at different pipeline stages
Palette's stages (see `README.md` "How it's wired"):

| Quality | Decided in | Component to fine-tune |
|---|---|---|
| Visual density / "not too busy" | layout + content-per-slide | **designer/coder LoRA** |
| Storytelling arc (Duarte sparkline) | narrative structure in `plan.md` | **crafter** (planner) |
| Emotional resonance | content + arc | mostly **crafter** |

> Important: today only the **designer/coder** is fine-tuned (the palette LoRA);
> the **crafter** is stock `gpt-oss-120b` (`config.py` ROSTER). Storytelling and
> emotion are largely set in `plan.md` — *before* the LoRA runs — so the
> storytelling goal argues for fine-tuning the **crafter** too. Decide which
> stage(s) you're targeting; it changes the reward plumbing.

## Measuring the three qualities (by difficulty)

The reward function is the whole ballgame in RL. Be honest about which signals
are cheap-and-robust vs. subjective-and-gameable.

### A. Visual density — deterministic, cheap, unhackable ✅
Nearly already present. `detector.py` `_detect()` already extracts every text
line, shape, and char bbox via pdfplumber. From that same output, compute a
per-slide **density vector** with zero model calls:

- words/slide, `textlen` (already computed), reading-time estimate
- **text coverage ratio** = Σ(text bbox area) / canvas area
- **whitespace ratio** = 1 − (union of all element bboxes / canvas)
- element count, bullet count & max nesting depth
- **hierarchy ratio** = largest-font size / body-font size
- image-to-text area ratio

Reward = negative distance from the archetype's target band:
- keynote → low coverage, high whitespace, large hero font
- document → high coverage allowed, **but the existing 8-class geometry defect
  count (`detector.defect_summary`) stays a hard penalty floor** — dense is OK,
  *broken* never is.

Deterministic + reproducible → ideal RL reward backbone, and doubles as the
regression metric for the local-model (Ollama) A/B comparison.

### B. Storytelling / Duarte sparkline — semi-objective via decomposition ⚠️
Don't ask a judge to "rate storytelling 1–10" (noisy, gameable). Decompose into
checkable sub-claims: have an LLM judge label each slide's narrative role
`{what-is, what-could-be, evidence, turning-point, call-to-action, new-bliss}`,
then score structural features:

- alternation/contrast between **what-is ↔ what-could-be** (sparkline oscillation)
- clear opening hook; **CTA near the end** followed by a "new bliss" close
- tension that builds then resolves (arc shape)

Decomposed checkable features have much better inter-rater reliability and are
far harder to reward-hack than a holistic score.

### C. Emotional resonance — judge or small classifier on the contour ⚠️
Score per-slide arousal/emotion (LLM judge or a small fine-tuned classifier),
then measure the **emotional contour**, not a single number: persuasive decks
should show *contrast* — peaks and valleys, with a peak at the CTA, not a
flatline. Reward = emotional range + peak placement. Downweighted for the
document archetype (neutral is fine there).

## RL design notes

- **SFT cold-start first.** Pure RL from the current LoRA will be sample-starved
  on sparse subjective reward. Build archetype-tagged plans + exemplar decks,
  SFT to get archetype-conditioned behavior, *then* RL to sharpen.
- **Condition on the archetype** via a control token / system instruction so one
  model serves all three, and the reward reads the same tag.
- **Method by axis — don't dump a gameable judge into GRPO:**
  - Objective axis (density + geometry): **GRPO/PPO with the programmatic
    reward** — cheap, no reward model, unhackable. Safest place to start.
  - Subjective axis (story + emotion): **DPO/RLAIF on pairwise preferences**
    from a *frozen, stronger* judge (or human pairs). DPO is stabler than
    PPO-with-a-reward-model; pairwise is less hackable than absolute scores.
- **Reward hacking is the main risk on B and C.** Mitigations: keep the
  deterministic density/defect term as a non-negotiable floor; use a judge from
  a *different model family* than the policy; prefer pairwise; anchor
  periodically against a small human-rated held-out set to detect judge drift.

## Pragmatic staged path

1. **Build the deterministic density-reward module** on top of `detector.py`
   (no new infra; immediately useful as both an RL reward term and an eval
   metric). ← concrete, can prototype now.
2. **Define the 3 archetypes as target bands** over that vector + write the
   LLM-judge rubric for the Duarte sparkline.
3. **SFT** an archetype-conditioned model (crafter and/or designer).
4. **RL**: GRPO on the objective reward; DPO on story/emotion preferences.

## Open questions to resolve before building

1. **Which archetype first?** Keynote density is the easiest fully-deterministic
   win; persuasive/Duarte is the most novel but needs the judge harness.
2. **Which stage to fine-tune** — crafter (arc/content), designer LoRA
   (density/layout), or both? Storytelling leans toward the crafter, which is
   *not* currently fine-tuned.
3. **Subjective axis data** — do we have / can we generate human preference
   pairs, or is the judge an LLM (RLAIF)? Decides DPO-on-human vs DPO-on-AI.

## Relevant code anchors

- `detector.py` `_detect()` — bbox extraction; basis for the density vector.
- `detector.py` `defect_summary()` → `{defects, textlen}` — geometry floor.
- `refine.py` verify gate (~line 436) — existing accept/revert pattern.
- `config.py` ROSTER — which model serves each role (crafter not fine-tuned).
- `intake.py` — Stage 1 crafter (request + refs → plan.md); where arc is set.
- `prompts.py` / `harness_prompts.py` — the SFT prompt contracts.
