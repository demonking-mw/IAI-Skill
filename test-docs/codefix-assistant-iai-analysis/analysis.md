# IAI Analysis: CodeFix — An Interactive AI-Powered Code Debugging Assistant

## Paper Overview

CodeFix is a VS Code extension that assists developers in identifying and fixing bugs by combining direct code editor interactions with a large language model backend. The system addresses the challenge of contextual precision: rather than processing an entire codebase, it requires the developer to actively scope the debugging task by selecting a suspicious code region and describing the observed problem in natural language. This selection-plus-description package is sent to a fine-tuned LLM trained on bug-fix pairs.

The human's role is threefold: first as a scoper (selecting the suspect region), then as a describer (writing the natural language bug description), and finally as an inspector-approver (reviewing and accepting or rejecting each proposed fix via inline UI controls). The AI's role is to analyze the scoped artifact, generate candidate fix locations, and surface those candidates as interactive markers in the editor — not to apply changes autonomously.

The interaction flow is explicitly designed around human oversight. An early auto-apply prototype was abandoned after user studies showed frustration and reduced trust; the current design keeps the developer in the Director role at all stages. Each proposed fix is a candidate, not a commit, and the developer must explicitly accept each one.

The architecture consists of a frontend VS Code extension (handling selection, text input, marker rendering, and accept/reject controls) and a backend LLM API. The LLM returns a structured JSON payload listing candidate lines with proposed replacement text and confidence scores. The extension renders these as orange-underlined interactive markers with inline diff panels and action buttons.

A notable design decision is that the developer's code selection does double duty: it scopes the LLM's analysis window (reducing cost and improving precision) and signals intent — it is both a technical constraint and a semantic gesture. This dual function of the interaction gesture is central to the system's IAI character.

## Figure Analysis

**Figure 1 (Main UI):** Shows a Python code editor with three orange-underlined lines (interactive markers). A floating panel to the right lists three candidate fix locations with confidence scores. The first candidate is expanded, displaying a side-by-side diff of the current line versus the proposed fix, with "Accept" and "Reject" buttons below. The user interacts by clicking markers to inspect diffs and pressing Accept/Reject. This confirms: (a) A (the code artifact) is present and central; (b) G → I is active (the LLM generates the markers/candidates); (c) H → I → A is the final step (the developer's button click writes the fix).

**Figure 2 (Architecture Diagram):** User (editor) → Selection + Text Input → API Request → LLM Backend → Candidate Fixes JSON → Marker Renderer → Interactive Markers → User Accept/Reject → File Write. This block diagram confirms the full flow: the artifact (selected code) and text prompt both enter the LLM, the LLM produces interactive markers, and human action on those markers produces the final artifact change.

## IAI Entity Identification

| Entity | Present? | Concrete Role in This System |
|--------|----------|------------------------------|
| H (Human) | Yes | The developer who selects the code region, writes the bug description, and accepts/rejects each proposed fix |
| I (Interaction) | Yes | Two distinct interaction gestures: (1) text selection to scope the code region (pre-invocation); (2) clicking Accept/Reject on inline markers (post-invocation) |
| T (Text Prompt) | Yes | The developer's natural language bug description (e.g., "this function returns None when the input list is empty instead of returning an empty dict") |
| Aug (Augmented Instruction) | Yes | The combined API request payload: selected code snippet + natural language description + file context (language, visible function signatures) — a machine-readable instruction bridge synthesizing I, T, and A |
| G (GenAI) | Yes | The fine-tuned LLM backend, acting first as Analyzer (Clarifier role: G → I, surfacing candidate markers) and then implicitly as Generator when accepted fixes are written to the file |
| A (Artifact) | Yes | The source code file; specifically the selected code region (pre-invocation) and the modified file after accepted fixes are applied (post-invocation) |

## Active Relations

(1) H → I — The developer highlights the suspicious code region using text selection; this discrete GUI action scopes the analysis.

(1) H → T — Concurrently, the developer types the natural language bug description; this externalizes intent linguistically.

(2) I → A — The selection gesture pins intent to a specific segment of the artifact (the selected lines), resolving referential ambiguity over which part of the codebase to analyze.

(2) I → Aug — The selection data (character offsets, selected lines) is encoded into the API request payload as a structural constraint.

(2) T → Aug — The natural language description is synthesized into the same API request payload alongside the selection data.

(2) A → Aug — The selected code region (plus file context: language, visible function signatures) is extracted and included in the instruction payload sent to the LLM.

(3) Aug → G — The combined instruction payload (selection + text + code context) is sent to the LLM backend for analysis.

(4) G → I — The LLM returns candidate fix locations; the extension renders these as interactive orange-underline markers in the editor, shifting the developer from author to inspector.

(5) H → I — The developer clicks a marker to expand the inline diff panel, and then clicks Accept or Reject.

(6) I → A — The Accept action writes the proposed replacement text to the source file; the artifact is modified.

**Human Mediation Check:** No G → Aug path exists. The AI cannot modify the instruction payload or re-invoke itself. All G output (candidate markers) flows through H → I before any artifact change occurs. Human agency is fully preserved.

## IAI Entity-Relation Graph

```
  [H] ──(1)──→ [I] ←────────(4)────────── [G]
   │             │↘(2)                      ↑
  (1)           (2)↘                       (3)
   ↓             ↓   ↘(2)                   │
  [T] ──(2)──→ [Aug] ←──(2)────────────── [A]
                                  (2)↗
                            [I] ──(2)──→ [Aug]
```

Simplified linear rendering:

```
  [H] ──(1)──→ [I]                          [G]
   │             │  \(2)                     ↑
  (1)           (2)   \                     (3)
   ↓             ↓     ↘                     │
  [T] ──(2)──→ [Aug] ←─(2)── [A]           │
                    └──────────────────────→(3)

  Post-invocation:

  [G] ──(4)──→ [I] ──(5,H)──→ [I] ──(6)──→ [A]
```

Full graph with all active relations:

```
  [H] ──(1)──→ [I] ←──(4)────────────── [G]
   │             │↘(2)                    ↑
  (1)          (2) ↘(2)                  (3)
   ↓             ↓    ↘                   │
  [T] ──(2)──→ [Aug] ←─(2)────────────[A]

  Then (post-invocation):
  [H]──(5)──→[I]──(6)──→[A]

  Legend:
    (1) Human-initiated: H scopes region (H→I) and writes description (H→T) simultaneously
    (2) Pre/peri-invocation synthesis: I, T, A all feed Aug; I also pins A segment
    (3) Aug→G: instruction payload sent to LLM
    (4) AI-initiated: G returns candidate markers (G→I), shifting H to inspector role
    (5) Human-mediated: H clicks marker to inspect and accept/reject
    (6) Human-approved write: accepted fix applied to artifact (I→A)
```

## Paradigm Classification

**Primary Paradigm: P12 — Interactive Artifact Refinement**

**Extended by P4 elements in the pre-invocation phase.**

### Justification

**1. Timing:** The primary interaction loop is post-invocation. The LLM is called first (given the scoped code + description), and only after it returns do the interactive markers appear for the developer to engage with. The developer's review and accept/reject actions are definitively post-invocation. However, the pre-invocation selection phase (I → A) also carries P4 characteristics — the selection grounds the artifact into the instruction. This makes CodeFix a **chained paradigm system**: a P4-flavored pre-invocation scoping phase feeds into a P12 post-invocation refinement loop.

**2. Resources:** Strongly artifact-grounded. The existing code (A) is the central resource. The LLM cannot operate without it — the selected code region is a required input, not optional context. The text prompt supplements the artifact but does not replace it.

**3. Graph match:**
- P12 canonical flow: `A → G → I → A`
- CodeFix active relations: A → Aug → G (step 3), G → I (step 4), H → I → A (steps 5–6)
- The A → G → I → A spine is present and intact. The additions (T and the pre-invocation I → A scoping) are augmentations that enhance precision without altering the paradigm's fundamental character.
- The H-mediated accept/reject step between G → I and I → A is consistent with the IAI Human Mediation Rule and is a defining feature of P12.

### Chained Paradigms

**Phase 1 — P4 (Referenced Artifact as Instruction):** Before invoking the LLM, the developer selects a code region (H → I → A → Aug) and writes a bug description (T → Aug). The selection pins intent to a specific artifact segment, resolving referential ambiguity over which code to debug. This is the canonical P4 pattern.

**Phase 2 — P12 (Interactive Artifact Refinement):** After invocation, the LLM generates candidate fix markers (G → I). The developer inspects each marker and explicitly accepts or rejects the proposed change (H → I → A). This is the canonical P12 pattern. The AI identifies candidate issues in A, initiates interaction for H to inspect, and the human's approval drives the final artifact change.

### Novel Patterns

The combination of confidence scores rendered alongside the interactive markers introduces a transparency mechanism not explicitly modeled in the standard P12 definition. The confidence score is G-generated metadata that accompanies G → I, giving H a basis for triage (which markers to inspect first). This is a lightweight extension of G → I that enhances the human's ability to exercise meaningful oversight — a positive agency-preserving innovation.

The grouping of multi-line bug fixes into accept/reject units (rather than line-by-line) is another notable design: it enforces coherence constraints that reflect the semantic structure of the bug, preventing the developer from accidentally accepting a partial fix.

## Conclusion

**P12 — Interactive Artifact Refinement (grounded by P4 pre-invocation scoping).** A human developer selects a suspicious code region and describes the observed bug for GenAI to identify candidate fix locations and surface them as interactive editor markers. The LLM backend analyzes the scoped artifact and returns structured candidates; the VS Code extension renders these as orange-underline markers with inline diffs and Accept/Reject buttons. The developer reviews each candidate and explicitly approves or discards each proposed change, which is then written to the source file.

What makes this design notable from an IAI perspective is its explicit rejection of autonomous action. The abandoned auto-apply prototype represented a G → A path without H mediation — a pattern the IAI model flags as an agency risk. By routing all fixes through G → I → H → I → A, CodeFix preserves the developer as the final decision-maker at every change. The selection-based scoping phase (P4) further reinforces this: the developer must actively bound the AI's analysis scope, preventing unbounded artifact access. The confidence scores surfaced alongside markers are a transparency augmentation to the G → I relation, giving the human a rational basis for triage rather than blind trust. Human agency is firmly maintained throughout both phases of the interaction chain.
