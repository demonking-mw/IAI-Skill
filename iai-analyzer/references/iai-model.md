# IAI Model Reference

## Table of Contents
1. [Six Core Entities](#entities)
2. [Semantic Relations](#relations)
3. [Classification Axes](#axes)
4. [The 12 Atomic Paradigms](#paradigms)
5. [Analysis Checklist](#checklist)

---

## Six Core Entities {#entities}

| Symbol | Name | Role |
|--------|------|------|
| H | Human | Holds intent; director of the system |
| I | Interaction | Focused non-textual GUI actions (click, brush, drag) |
| T | Text Prompt | Free-form natural language expressing abstract intent |
| Aug | Augmented Instruction | Machine-readable instruction bridge synthesizing T, I, A |
| G | GenAI | Model as Generator OR Clarifier (one role per atomic graph) |
| A | Artifact | Target domain object (code, image, text, etc.) |

---

## Semantic Relations {#relations}

| Relation | Flow | What it means |
|----------|------|---------------|
| H → T | Human writes prompt | Linguistic externalization of intent |
| H → I | Human acts on GUI | Discrete control signals beyond language |
| I → Aug | Interaction encoded | GUI constraints synthesized into instruction payload |
| T → Aug | Text synthesized | Abstract goals integrated into machine-readable bridge |
| I → A | Interaction grounds artifact | Pins intent to a specific artifact segment (solves referential ambiguity) |
| A → Aug | Artifact constrains | Specific artifact features extracted into instruction |
| A → G | Artifact contextualizes | Model receives raw domain state for processing |
| G → I | AI proposes interaction | AI suggests widgets/options; human is shifted from author to editor |
| G → A | AI transforms artifact | Final execution: model modifies or creates artifact |

**Human Mediation Rule**: G cannot produce Aug directly. Any G → I path must be mediated by H (via I → Aug or I → T). This preserves human agency and prevents the AI from prompting itself.

---

## Classification Axes {#axes}

### Timing Axis
- **Pre-invocation**: Interactions occur BEFORE G is called → maximizes intent clarity
- **Post-invocation**: Interactions occur AFTER initial result → supports exploration and refinement

### Resource Axis
- **Prompt-only**: No existing artifact; user starts from blank canvas
- **Artifact-grounded**: Existing artifact present; Aug must incorporate A → Aug constraints

---

## The 12 Atomic Paradigms {#paradigms}

### Class 1: Pre-invocation, Prompt-only (P1–P3)

**P1 — Interactive Prompt Enhancement**
Flow: `H → I → T → G → A`
I enhances/refines the language of T before invoking G. GUI helps the user write better text.

**P2 — Interactive Prompt Organization**
Flow: `H → I → T → Aug → G → A`
I adds non-linguistic structural logic (e.g., task tree, ordering) to supplement T.

**P3 — Interaction as Part of Instruction**
Flow: `H → I → Aug` and `T → Aug → G → A`
User actions (e.g., sketching, drawing) provide non-linguistic intent alongside T.

### Class 2: Pre-invocation, Artifact-grounded (P4)

**P4 — Referenced Artifact as Instruction**
Flow: `H → I → A → Aug`, `T → Aug → G → A`
User selects/extracts a segment of A; that segment + T are synthesized into Aug. Primary solution for referential ambiguity in editing tasks.

### Class 3: Post-invocation, Prompt-only (P5–P8)

**P5 — AI-driven Prompt Suggestion**
Flow: `H → T → G → I → T`
G acts as Clarifier, proposing textual refinements that H adopts via I.

**P6 — AI-driven Prompt Decomposition**
Flow: `H → T → G → I → Aug`
G externalizes its reasoning into an editable graph/structure. H becomes editor, not author.

**P7 — Generative Prompt Control Widgets**
Flow: `H → T → G → I → Aug`
G generates parameter-level widgets (sliders, toggles, weight controls) to augment the prompt.

**P8 — Generative Artifact Control Widgets**
Flow: `G → A` and `G → I`, then `H → I → A`
G generates artifact AND a persistent set of widgets for direct manipulation. H steers via widgets.

### Class 4: Post-invocation, Artifact-grounded (P9–P12)

**P9 — Artifact to Structured Instruction**
Flow: `A → G → I → T → Aug`
G analyzes A, proposes structured follow-up choices (menus, options). H selects → feeds T.

**P10 — Artifact to Multimodal Instruction**
Flow: `A → G → I`, `A → Aug`, `T → Aug`
G parses A to suggest multimodal mappings; H confirms to build Aug. Both A and T feed Aug.

**P11 — Artifact-driven Prompt Enhancement**
Flow: `H → T → Aug` and `A → G → I → Aug`
G suggests contextual actions based on A that feed directly into Aug. T also feeds Aug independently.

**P12 — Interactive Artifact Refinement**
Flow: `A → G → I → A`
G identifies candidate issues in A and initiates interaction for H to inspect and fix (e.g., debugging).

---

## Analysis Checklist {#checklist}

When analyzing an AI agent design, answer these questions:

1. **Nodes present**: Which of H, I, T, Aug, G, A are present?
2. **G's role**: Is G a Generator (G → A) or Clarifier (G → I)? Or both in sequence (chained)?
3. **Timing**: Does the primary interaction happen before or after G is first invoked?
4. **Resource**: Is there an existing artifact A that grounds the interaction?
5. **Relations active**: List all active relations in order of execution
6. **Human mediation**: Is there any G → Aug path that bypasses H? (Flag as agency risk if so)
7. **Paradigm match**: Which P1–P12 best matches the primary flow? Are multiple paradigms chained?
8. **Novel patterns**: Does the design add relations not in standard paradigms? What do they enable?
