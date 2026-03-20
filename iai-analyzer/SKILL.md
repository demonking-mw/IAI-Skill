---
name: iai-analyzer
description: Analyzes AI agent designs from research papers or design documents using the Interaction-Augmented Instruction (IAI) model. Use this skill whenever the user wants to: analyze a paper or design doc about an AI agent, classify an agent design using the IAI paradigm (P1-P12), understand the human-AI interaction flow in a proposed system, map out which of the six IAI entities (H, I, T, Aug, G, A) are present in a design, or produce an IAI entity-relation graph and paradigm classification from a PDF or Markdown file. Trigger on phrases like "analyze this paper", "classify this agent", "what IAI paradigm is this", "run IAI analysis", or any request involving a PDF/doc about an AI system.
---

# IAI Analyzer

Analyze AI agent designs from research papers or design documents using the **Interaction-Augmented Instruction (IAI)** model. Produce a structured analysis including an entity-relation graph, paradigm classification, and written interpretation.

## Input Handling

Determine the input type before anything else:

**If `.md` file**: proceed directly to Step 1.

**If `.pdf` file**:
- Use the Read tool to read the PDF. For papers longer than 20 pages, read in chunks (pages 1-20, then 21-40, etc.) until you have enough to understand the agent design — you don't always need the full paper, but you need enough to understand the system architecture.
- When you encounter figures or images described in the PDF, note them explicitly: describe what the figure depicts, especially if it shows a UI, interaction flow, or agent architecture diagram. These are often the most important evidence for IAI classification.
- Mentally reconstruct the system from the text + figure descriptions as if you were reading a `.md` file.

## Step 1: Interpret Figures and Diagrams

Before generating your analysis overview, scan all figures/images in the document. For each figure, ask: **does this show the AI agent's design, interface, or interaction flow?**

If yes, extract from the figure:
- What UI elements are present (buttons, text fields, sliders, canvases, panels)?
- What is the user doing (clicking, typing, brushing, selecting)?
- What does the AI produce (text, images, code, suggestions)?
- Is there an existing artifact the user is working with?
- Is the AI proposing options for the user to choose from, or directly generating output?

Note these observations — they are primary evidence for your IAI classification.

## Step 2: Overview of the AI Agent

Write a brief overview (3–5 paragraphs) of the proposed AI agent system, focused on:
- What task does the system help the user accomplish?
- What does the human do? What does the AI do?
- Are there existing artifacts involved (documents, code, images)?
- How does the interaction flow — who initiates what, in what order?
- Are multiple AI components or agents involved?

Ground this in both the paper text and your figure observations.

## Step 3: IAI Analysis

Read `references/iai-model.md` now — it contains the full entity definitions, relation semantics, and paradigm descriptions you need.

### 3a. Entity Identification

For each of the six IAI entities, state whether it is present in the system and what it concretely corresponds to:

| Entity | Present? | Concrete Role in This System |
|--------|----------|------------------------------|
| H (Human) | Yes/No | [what the human does] |
| I (Interaction) | Yes/No | [the specific GUI actions, e.g., clicking regions, brushing strokes] |
| T (Text Prompt) | Yes/No | [the natural language input, if any] |
| Aug (Aug. Instruction) | Yes/No | [the synthesized instruction bridge, if present] |
| G (GenAI) | Yes/No | [the model, its role: Generator/Clarifier] |
| A (Artifact) | Yes/No | [the artifact type: code, image, document, etc.] |

### 3b. Active Relations

List every active relation in the system, numbered by their sequence order.

**Numbering rule — this is the key to getting it right:** Two relations get the **same step number** if and only if neither depends on the other completing first (they are truly parallel). A relation gets a **higher step number** only when it cannot begin until a prior step has finished. Ask yourself: "Could these two things happen at the same time, or must one wait for the other?" If they can happen in parallel, they share a number. If one feeds the other, they get different numbers.

Examples:
- H→I and H→T when the user draws a sketch *and* types a prompt before clicking Generate → **same number** (neither depends on the other)
- I→Aug and T→Aug when both the sketch encoding and text encoding feed into the same instruction bridge → **same number** (both are inputs to the same next step)
- Aug→G must wait for both I→Aug and T→Aug to complete → **higher number** than the encoding steps

Format each as: `(N) X → Y — [one-sentence explanation of what information flows here]`

Check each possible relation systematically:
- H → T, H → I
- I → T, I → Aug, I → A
- T → Aug, T → G
- Aug → G
- A → Aug, A → G
- G → A, G → I

**Human Mediation Check**: If you find a G → Aug path (AI directly modifying the instruction without human involvement), flag this as an agency risk.

### 3c. IAI Graph (ASCII)

Render the entity-relation graph using this fixed node layout:

```
  [H]    [I]    [A]
  [T]   [Aug]   [G]
```

Draw arrows between nodes using: `→ ← ↑ ↓ ↗ ↘ ↙ ↖` and label each with its sequence number `(N)`.

Use this spatial convention for arrow routing:
- Left-right relations in same row: horizontal arrows (`→`, `←`)
- Top-bottom relations in same column: vertical arrows (`↑`, `↓`)
- Diagonal relations (e.g., H→Aug, G→I, I→A, A→Aug): diagonal arrows (`↗`, `↘`, `↙`, `↖`)
- Relations that skip nodes: use dashes to span the distance, e.g., `──(1)──→`

Draw ONLY active relations. Inactive node pairs should have no arrow between them. Add a brief legend below the graph distinguishing AI-initiated edges (G→*) from human-initiated edges (H→*) and other flows.

**Example** — for P10 (A→G→I, A→Aug, T→Aug):
```
  [H] ─(3)→ [I] ←────(2)────── [G]
   │          ↑↖(3)              ↑
  (3)         │   (3)↘          (1)
   ↓          │       ↘         │
  [T] ─(3)→ [Aug] ←──(3)──── [A]

  Legend:
    (1) AI-initiated (A→G)
    (2) AI-initiated (G→I)
    (3) Human-mediated (multiple concurrent flows)
```

### 3d. Paradigm Classification

State the primary paradigm (P1–P12) that best matches this system's interaction flow. If the system combines multiple paradigms or chains them, list each and explain the chain.

**Primary Paradigm**: `PX — [Name]`

Justify with:
1. **Timing**: Pre- or post-invocation? Why?
2. **Resources**: Prompt-only or artifact-grounded? Why?
3. **Graph match**: Which relations in the system match the canonical paradigm definition?

**Chained paradigms** (if applicable): Describe the sequence, e.g.:
> "The system first applies P5 (AI-driven Prompt Suggestion) to clarify the user's intent, then transitions to P8 (Generative Artifact Control Widgets) for the final output phase."

**Novel patterns** (if applicable): If the system introduces relations or structures not covered by P1–P12, describe what is novel and what capability it enables.

## Step 4: Create Output Folder and Write Results

1. Determine the input file's directory. Create the output folder **in that same directory**, named: `{paper-name}-iai-analysis/` (use the paper's actual name, lowercase, hyphens for spaces, no special characters).

2. Write the full analysis to `{paper-name}-iai-analysis/analysis.md`. Structure it as:

```markdown
# IAI Analysis: [Paper Title]

## Paper Overview
[Your Step 2 overview]

## Figure Analysis
[Key observations from figures]

## IAI Entity Identification
[Step 3a table]

## Active Relations
[Step 3b numbered list]

## IAI Entity-Relation Graph
[Step 3c ASCII graph]

## Paradigm Classification
[Step 3d with justification]

## Conclusion
[Step 5 below]
```

## Step 5: Conclusion

Write a final conclusion (1–2 paragraphs) in the style used by the IAI paper authors:

> **[PX — Paradigm Name].** A human [performs action X] for GenAI to [achieve outcome Y]. [Describe the concrete mechanism in 1-2 sentences]. [Comment on what makes this design notable from an IAI perspective — e.g., how it preserves human agency, resolves referential ambiguity, or introduces a novel interaction pattern.]

If the system chains paradigms, write one such paragraph per paradigm in the chain.

Include a final observation on **human agency**: is the human firmly in the Director role throughout, or are there points where the AI could act without meaningful human oversight?

---

## Reference Files

- `references/iai-model.md` — Full IAI entity/relation definitions and all 12 paradigm descriptions. **Read this before Step 3.**
