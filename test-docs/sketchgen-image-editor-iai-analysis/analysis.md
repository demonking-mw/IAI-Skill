# IAI Analysis: SketchGen: Sketch-Guided Generative Image Synthesis

## Paper Overview

SketchGen is a creative tool for digital artists that enables sketch-conditioned photorealistic image generation. The central problem it addresses is that standard text-to-image systems lack reliable spatial control: a user who writes "a dog sitting on the left side of the image near a tree" may receive a generation where the dog is centered or the tree is absent. SketchGen resolves this by separating spatial intent from semantic intent — the user expresses spatial composition through a freehand sketch, and expresses style and content through a natural language text prompt.

The human's role in the system is twofold and entirely pre-invocation. First, the user draws a rough freehand sketch on a blank canvas using basic drawing tools (pencil, circle, rectangle, eraser). Even highly abstract sketches — blobs and sticks — are sufficient because the sketch's role is to encode spatial layout, not visual fidelity. Second, the user types a natural language prompt describing the desired style and semantic content (e.g., "a golden retriever sitting near an oak tree, golden hour lighting, photorealistic"). Only after both inputs are provided does the user click "Generate" to invoke the AI.

The AI's role is that of a pure Generator. The system's architecture encodes the sketch via a CNN-based encoder into a spatial feature map, and encodes the text prompt via CLIP into a semantic embedding. These two representations are fused into a single conditioning tensor (the Augmented Instruction) which is then passed to a latent diffusion model. The diffusion model generates a photorealistic image that respects both the sketch's spatial layout and the text's semantic description.

SketchGen operates entirely on a blank canvas — there is no pre-existing source image. This distinguishes it from inpainting or editing tools. The sketch is not a source artifact to be modified; it is a structural seed that encodes non-linguistic spatial intent alongside the text prompt's linguistic semantic intent. The system's expressiveness comes precisely from the fusion of these two modalities, as shown by the ablation study: sketch-only conditioning produces correct layout but bland output, while text-only conditioning produces rich content but ignores spatial composition.

The user study with 24 digital artists confirms the system achieves its design goals: significantly higher spatial accuracy ratings compared to text-only baselines (4.3 vs. 2.1 on a 5-point scale) while maintaining competitive style quality scores.

## Figure Analysis

**Figure 1 (Interface Overview):** The split-panel interface makes the dual-input nature of the system visually explicit. The left panel is a drawing canvas showing the user's rough sketch — a blob shape in the lower-left representing a dog, and vertical lines in the upper-right representing a tree. A toolbar above the canvas provides pencil, circle, rectangle, and eraser tools. The right panel displays the AI-generated photorealistic output: a golden retriever seated near an oak tree with warm golden lighting. Below both panels is a text input field containing the natural language prompt and a blue "Generate" button. The interface clearly separates the two input modalities (sketch on left, text below) and the single AI output (image on right), with a discrete invocation button separating input from generation.

**Figure 2 (System Pipeline Diagram):** The pipeline diagram confirms the augmented instruction architecture. The sketch canvas feeds into a CNN-based Sketch Encoder to produce a spatial feature map. The text prompt feeds into CLIP to produce a semantic embedding. Both are concatenated into a combined conditioning tensor, which is then passed to the latent diffusion model to produce the generated image. This directly illustrates the I → Aug and T → Aug → G → A flow.

**Figure 3 (Ablation):** The three-way comparison (sketch-only, text-only, combined) confirms that neither modality alone is sufficient and that the fusion (the augmented instruction) is the key design innovation. Sketch-only yields spatial fidelity without content richness; text-only yields content richness without spatial fidelity; combined achieves both. This validates the I → Aug and T → Aug design as the core contribution.

## IAI Entity Identification

| Entity | Present? | Concrete Role in This System |
|--------|----------|------------------------------|
| H (Human) | Yes | The digital artist who draws the freehand sketch and types the text prompt before invoking generation |
| I (Interaction) | Yes | Freehand drawing gestures on the canvas (pencil strokes, shapes, blobs) that define the spatial layout of the desired image |
| T (Text Prompt) | Yes | Natural language description of style and semantic content (e.g., "a golden retriever sitting near an oak tree, golden hour lighting, photorealistic") |
| Aug (Augmented Instruction) | Yes | The combined conditioning tensor synthesizing the CNN-encoded sketch feature map and the CLIP-encoded text embedding; the unified signal passed to the diffusion model |
| G (GenAI) | Yes | Latent diffusion model acting as Generator only (G → A); no clarifier or suggestion behavior is present |
| A (Artifact) | Yes | The generated photorealistic image (output artifact); no pre-existing source image is used — the canvas starts blank |

## Active Relations

(1) H → I — The human draws freehand strokes and shapes on the blank canvas, encoding spatial layout intent through non-linguistic gesture.

(1) H → T — The human types a natural language prompt in the text field, encoding style and semantic content intent through language. Parallel to H → I; neither depends on the other completing first.

(2) I → Aug — The sketch is processed by a CNN-based encoder into a spatial feature map that becomes one half of the augmented conditioning tensor.

(2) T → Aug — The text prompt is encoded by CLIP into a semantic embedding that becomes the other half of the augmented conditioning tensor. Parallel to I → Aug; both feed the same tensor construction step.

(3) Aug → G — The combined conditioning tensor (sketch features + text embedding) is passed as the conditioning signal to the latent diffusion model. Must wait for both I → Aug and T → Aug to complete.

(4) G → A — The diffusion model generates the photorealistic image that respects the sketch's spatial layout and the text's semantic description.

## IAI Entity-Relation Graph

```
  [H] ──(1)──→ [I]              [A]
   │             │                ↑
  (1)           (2)              (4)
   ↓             ↓                │
  [T] ──(2)──→ [Aug] ──(3)──→  [G]

  Legend:
    (1) Human-initiated (parallel): H draws sketch (H→I) and writes prompt (H→T)
    (2) Encoding (parallel): Sketch encoded to feature map (I→Aug); text encoded via CLIP (T→Aug)
    (3) System-mediated: Combined conditioning tensor passed to diffusion model (Aug→G)
    (4) AI-initiated: Diffusion model generates the output image (G→A)
```

## Paradigm Classification

**Primary Paradigm: P3 — Interaction as Part of Instruction**

Canonical P3 flow: `H → I → Aug` and `T → Aug → G → A`

SketchGen's active relations map precisely onto P3:
- H → I → Aug (sketch drawn by human, encoded into conditioning tensor)
- H → T → Aug → G → A (text typed by human, encoded and fused, drives generation)

**Justification:**

1. **Timing**: Pre-invocation. All human inputs — both the sketch and the text prompt — are gathered before the model is invoked. The "Generate" button is the single, discrete invocation point. There is no iterative AI clarification step; the AI is called once after both modalities are ready.

2. **Resources**: Prompt-only. There is no pre-existing artifact. The canvas is blank at the start; the sketch is an instruction carrier, not a source image to be edited. This rules out P4 and all Class 4 paradigms (P9–P12), which require an existing artifact A grounding the interaction.

3. **Graph match**: The relations H→I, I→Aug, H→T, T→Aug, Aug→G, G→A match P3 exactly. The distinctive P3 signature is that I feeds Aug (not T) — the interaction carries non-linguistic information that cannot be expressed through text alone, which is precisely what SketchGen's sketch achieves. The document explicitly states: "This is information that cannot be typed — it must be drawn."

**No chained paradigms**: The system does not include a post-invocation refinement loop with AI-driven suggestions. The iterative refinement described (modify sketch, refine text, re-generate) is simply re-applying P3 from scratch rather than a structural shift to a post-invocation paradigm.

**No novel patterns**: SketchGen is a canonical, textbook implementation of P3. No relations outside the standard paradigm set are present.

## Conclusion

**P3 — Interaction as Part of Instruction.** A human draws a freehand spatial sketch and types a natural language style prompt for a latent diffusion model to generate a photorealistic image respecting both. The sketch is encoded into a spatial feature map and the text into a CLIP embedding; these are fused into a single augmented conditioning tensor that jointly drives generation. What makes this design notable from an IAI perspective is that it cleanly separates two fundamentally different channels of human intent — spatial/structural intent (expressed through drawing, a non-linguistic act) and semantic/stylistic intent (expressed through text) — and synthesizes them into a unified machine-readable instruction. The sketch solves the referential ambiguity that plagues purely textual spatial descriptions ("on the left side") by providing pixel-level spatial grounding that language alone cannot supply.

Human agency in SketchGen is firmly preserved throughout. The human is the sole author of both input modalities; the AI plays no clarifier role and makes no suggestions. There is no G → I path and no risk of the AI prompting itself. The Generate button marks an explicit, deliberate boundary between the human authoring phase and the AI generation phase. The only question of agency is that the iterative workflow — modify and re-generate — places the human in a trial-and-error loop rather than a more guided refinement process, but this reflects the blank-canvas, generative nature of the tool rather than any abdication of human control.
