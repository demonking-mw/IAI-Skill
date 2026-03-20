# SketchGen: Sketch-Guided Generative Image Synthesis

## Abstract

SketchGen is a creative tool for digital artists that enables sketch-conditioned image generation. Users draw rough freehand sketches on a canvas to define spatial composition and structure, then combine these sketches with a natural language style prompt to generate photorealistic images. The system uses a diffusion model conditioned on both the sketch (as a structural guide) and the text prompt (as a style and content guide). SketchGen targets artists who want to express spatial intent that text alone cannot convey while still leveraging the expressive range of language prompting.

## System Design

### Core Concept

Standard text-to-image systems are powerful but lack spatial control. A user who writes "a dog sitting on the left side of the image near a tree" may get a generation where the dog is centered or the tree is absent. SketchGen resolves this by letting the user draw a rough sketch — even stick figures and blobs are sufficient — that defines where objects should appear in the image.

### User Workflow

1. The user opens SketchGen to a blank canvas (no existing image is required).
2. The user **draws a freehand sketch** using basic drawing tools: pencil, shapes, eraser. The sketch defines the rough spatial layout (e.g., a blob on the left for "dog", vertical lines on the right for "tree").
3. The user types a **natural language prompt** in a text field describing the desired style and content (e.g., "a golden retriever sitting near an oak tree, golden hour lighting, photorealistic").
4. The user clicks **Generate**.
5. The system combines the sketch (as spatial conditioning input) and the text prompt into a unified conditioning signal and passes both to the diffusion model.
6. The diffusion model generates a photorealistic image that respects the sketch's spatial layout and the prompt's style description.
7. The generated image appears in the output panel.
8. If unsatisfied, the user can modify the sketch, refine the text prompt, or both, and re-generate.

### Technical Architecture

**Sketch Encoder**: A CNN-based encoder processes the user's sketch into a spatial feature map.

**Text Encoder**: CLIP encodes the text prompt into a semantic embedding.

**Conditioning**: Both the sketch features and the CLIP embedding are passed to the diffusion model via cross-attention conditioning. The sketch provides layout control; the text provides semantic and style control.

**Diffusion Model**: A latent diffusion model (LDM) that synthesizes the final image.

**Augmented Instruction Construction**: Internally, the system combines the sketch feature map and the text embedding into a single conditioning tensor (the augmented instruction) before it is passed to the diffusion model. This synthesis step is what enables the model to reason jointly about spatial layout (from sketch) and semantic content (from text).

### Key Design Decisions

#### Sketch as Non-Linguistic Intent
Text prompts cannot reliably specify spatial arrangement. A user's sketch is a non-linguistic communication act that expresses exactly where and how large objects should appear. This is information that cannot be typed — it must be drawn.

#### Why Blank Canvas (Prompt-only)?
SketchGen operates without a source image. The user is creating from scratch, not editing an existing image. This distinguishes it from inpainting tools that require an existing artifact to modify. The sketch itself becomes the structural seed, not a pre-existing image.

#### Sketch + Text Fusion
Neither modality alone is sufficient. The sketch provides layout fidelity; the text provides content quality. Their fusion in the conditioning signal is what gives the system its expressiveness.

## Figures

### Figure 1: Interface Overview
Split-panel interface. Left panel: the drawing canvas with user's rough sketch — a blob shape in the lower-left labeled implicitly as a dog, with two vertical lines in the upper-right representing a tree. A toolbar above provides pencil, circle, rectangle, and eraser tools. Right panel: the generated photorealistic image showing a golden retriever seated at the left near an oak tree with warm golden lighting. Below both panels is a text input field containing the user's prompt and a blue "Generate" button.

### Figure 2: System Pipeline Diagram
Flow diagram: Sketch Canvas → Sketch Encoder → Spatial Feature Map → [concatenated with] → CLIP Embedding ← Text Prompt. Combined tensor → Diffusion Model → Generated Image.

### Figure 3: Ablation — Sketch-only vs. Text-only vs. Combined
Three side-by-side image comparisons showing: (a) sketch-only conditioning produces correct layout but bland, textureless output; (b) text-only conditioning produces rich content but ignores spatial composition; (c) combined conditioning achieves both spatial fidelity and content richness.

## Evaluation

A user study with 24 digital artists showed that SketchGen produced images rated significantly higher on "spatial accuracy" compared to text-only baselines (4.3 vs. 2.1 on a 5-point scale), while maintaining competitive style quality scores.
