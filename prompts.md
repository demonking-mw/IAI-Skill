skill-building



I am building a skill to analyze proposed AI agents in various researches based on a newly discovered agent-human interaction analysis paradigm from a research paper. 
Here is a summary of how the agent-human interaction analysis paradigm (the IAI model) works:

YOUR TASK: With the below information, build me a skill that takes in a design document or research paper (in .md or in .pdf), analyze it and give me its categorization using the IAI model. The result of the analysis using your skill should capture the information of the image in the workspace (/research/image.png), but in text/ascii-art format. In fact, the image mentioned is the result of an analysis that your skill need to automate, but done by a human and made into an image.

Here is the detail on how the skill should be:
1. figure out the input shape (design doc or research paper?)
1.1 if pdf: use some pdf analysis tool to turn the pdf into a similar .md file.
1.2 With the .md file, interpret each image: does it capture the AI agent design? if so, give more detail.
2. With the .md file and details of each image, describe the ai agent being proposed
2.1 First go through all of the content and genreate an overview of the AI agent, focusing on human/ai/artifact interaction and things mentioned by the IAI model design
2.2 With this info, analyze the ai agent design using the IAI principle provided below
3. create a folder for the result and give it the name of paper_name-analysis, replaceing paper_name with the actual name
4. put the analysis from step 2 in a .md file in the folder
5. distill the analysis and give a final conclusion that captures how the AI agent design proposed by the input content fit in the IAI paradigm

IMPORTANT: You should ask me to clarify anything that is unclear before working on creating the skill

Below is the description for the paradigm
---


Interaction-Augmented Instruction: A Comprehensive Report on the IAI Model for Human-GenAI Collaboration

1. Introduction: The Evolution of the Human-AI Communication Paradigm

The current architectural shift in Generative AI (GenAI) systems has exposed the inherent friction between the flexibility of free-form text prompts and the precision of Graphical User Interface (GUI) interactions. While text prompts are highly expressive, they are fundamentally "coarse" and prone to referential ambiguity—a user cannot easily specify "the third pixel of the second red stroke" through natural language alone. Conversely, traditional GUI interactions offer granular control but remain tethered to predefined, rigid functional pathways that stifle the creative open-endedness of large models.

The Interaction-Augmented Instruction (IAI) model resolves this conflict by formalizing the synergy of these two modalities. The primary research question addressed is: How can systems effectively synthesize text prompts and GUI interactions to facilitate precise, controllable human-GenAI communication? By addressing this, the IAI model provides a framework with three distinct powers:

* Descriptive Power: Characterizing the underlying architecture of existing interaction flows.
* Discriminative Power: Identifying structural differences between design variations that appear similar on the surface.
* Generative Power: Serving as a blueprint for inventing novel interaction paradigms for emerging multi-agent or embodied scenarios.

Mastering these powers requires a rigorous understanding of the model's irreducible architectural components and their semantic interconnections.

2. The Architectural Foundations: Entities and Semantic Relations

The IAI model is formalized as an entity-relation graph. Its strength lies in its parsimony, reducing the infinite variety of user interfaces to six core entities and a set of semantically meaningful relations that define the state changes and information flow within a system.

The Six Core Entities

1. Human (H): The agent holding the intent. H acts as the director of the system, externalizing goals through T and I.
2. Interaction (I): Focused, non-textual GUI actions (e.g., clicking, brushing, dragging). I functions as a mediator of specificity.
3. Text Prompt (T): Free-form natural language authored by the human to convey abstract, high-level intent.
4. Augmented Instruction (Aug): The critical machine-readable "input bridge." Aug represents the synthesized payload—incorporating data from T, I, and A—that is normalized and encoded for the GenAI. It is the sole gateway for complex instructions.
5. GenAI (G): The model that interprets instructions. In this model, G occupies one of two functional roles: Generator (producing artifacts) or Clarifier/Interpreter (initiating interaction to resolve intent).
6. Artifact (A): The target domain object (e.g., code, image, text) that serves as both the context for G and the result of its operations.

The Semantic Relations Map

Relation	Information/Control Flow	Architectural Significance (So What?)
H \to T	Intent externalization	Establishes the linguistic anchor for human agency and high-level goal setting.
H \to I	Action performance	Provides discrete control signals or spatial constraints that language cannot specify.
I \to Aug	Non-linguistic encoding	Synthesizes GUI-based constraints into the instruction payload; requires Human Mediation to maintain agency.
T \to Aug	Linguistic synthesis	Integrates abstract goals into the machine-readable instruction bridge.
I \to A	Referential grounding	Pinpoints intent to specific artifact segments, solving the problem of referential ambiguity.
A \to Aug	Constraint derivation	Extracts specific artifact features or segments to be included as part of the instruction.
A \to G	Contextual provisioning	Supplies the model with the raw domain state necessary for contextualized processing.
G \to I	Mixed-initiative proposal	Enables the AI to suggest widgets or options, shifting the user from author to editor.
G \to A	State transformation	The final execution phase where G modifies or creates the target domain object.

The Concept of Atomicity and Human Mediation

The IAI model relies on the Atomic Paradigm Graph. For analytical clarity, G must play only one role per graph. Crucially, the model enforces a "Human Mediation" constraint: G cannot produce Aug directly. Any AI-initiated suggestion (G \to I) must be mediated by the human (I \to Aug or I \to T) to ensure provenance and prevent "agency collapse," where the AI prompts itself without user oversight.

3. The Taxonomy of Synergy: Classification by Timing and Resource

To navigate the landscape of GenAI design, the IAI model categorizes interactions along two principal axes: Interaction Timing and User Resources.

The Timing Axis

* Pre-invocation: Interactions occur before G is called. This maximizes intent clarity and referential fidelity, as the user defines constraints (e.g., selecting a code block) before execution.
* Post-invocation: Interactions occur after an initial result. This supports exploratory refinement, allowing the system to surface suggestions (G \to I) that reduce the user's cognitive load when intent is emergent or underspecified.

The Resource Axis

* Prompt-only: Scenarios where the user starts with a "blank canvas." The interaction focuses on organizing or enhancing linguistic inputs.
* Artifact-grounded: Scenarios where an existing object (e.g., a document or image) is present. Here, the Aug entity is fundamentally changed, as it must incorporate artifact-derived constraints (A \to Aug) to ground the instruction in a specific context.

4. Operational Analysis: The 12 Atomic Interaction Paradigms

These paradigms constitute the "periodic table" of HCI-AI design, providing a step-by-step information flow analysis for system architects.

Class 1: Pre-invocation, Prompt-only (P1–P3)

1. P1 (Interactive Prompt Enhancement): H \to I \to T \to G \to A. The user uses GUI elements to refine the natural language of T before invoking G.
2. P2 (Interactive Prompt Organization): H \to I \to T \to Aug \to G \to A. Interaction adds non-linguistic structural logic (e.g., a task tree) to the prompt.
3. P3 (Interaction as Part of Instruction): H \to I \to Aug and T \to Aug \to G \to A. User actions, such as sketching, provide non-linguistic intent that supplements the text.

Class 2: Pre-invocation, Artifact-grounded (P4)

1. P4 (Referenced Artifact as Instruction): H \to I \to A \to Aug, T \to Aug \to G \to A. The user interacts with A to extract a segment, which is synthesized with T into Aug. This is the primary solution for referential ambiguity in editing tasks.

Class 3: Post-invocation, Prompt-only (P5–P8)

1. P5 (AI-driven Prompt Suggestion): H \to T \to G \to I \to T. G acts as a clarifier, proposing textual refinements that the user adopts via I.
2. P6 (AI-driven Prompt Decomposition): H \to T \to G \to I \to Aug. G externalizes its internal reasoning into an editable graph, shifting the user to an "editor" role.
3. P7 (Generative Prompt Control Widgets): H \to T \to G \to I \to Aug. G generates parameter-level widgets (e.g., sliders for keyword weight) to augment the prompt.
4. P8 (Generative Artifact Control Widgets): G \to A and G \to I, then H \to I \to A. G generates an artifact and a persistent set of widgets for future direct manipulation.

Class 4: Post-invocation, Artifact-grounded (P9–P12)

1. P9 (Artifact to Structured Instruction): A \to G \to I \to T \to Aug. G analyzes A to propose structured follow-up choices.
2. P10 (Artifact to Multimodal Instruction): A \to G \to I, A \to Aug, T \to Aug. G parses A to suggest multimodal mappings that the user confirms to build Aug.
3. P11 (Artifact-driven Prompt Enhancement): H \to T \to Aug and A \to G \to I \to Aug. G suggests contextual actions based on A that feed directly into the Aug bridge.
4. P12 (Interactive Artifact Refinement): A \to G \to I \to A. Used for troubleshooting and correction; G identifies candidate elements in A and initiates an interaction for the user to inspect and fix (e.g., debugging a specific line of code).

5. The Generative Power: Strategic Implementation and Innovation

The IAI model is a tool for architectural invention, allowing designers to move beyond existing patterns.

* Pipeline Extension (Chaining): Designers can resolve "hallucination" or "wrong-path" errors by chaining paradigms. For example, inserting a P5 (AI-driven Suggestion) step before a P8 (Generation) step ensures the model clarifies ambiguous terms (e.g., "popularity") before wasting resources on an unwanted artifact.
* Structural Refinement: By adding a single relation, such as I \to Aug, to a P1 text editor, a designer can introduce multimodal inputs (e.g., voice-detected emotion or a color palette) that provide deeper steerability than text alone.
* Adapting to Emerging Scenarios: In Multi-Agent Systems, the IAI model treats each agent as a node and chains atomic graphs. This allows architects to determine exactly where human intervention (the "human in the loop") is required to maintain the role of Director.
* Paradigm Derivation via Inversion: Traditional flows are user-initiated (H \to T). By inverting the starting point to A \to G \to I, architects can design Proactive Assistants (e.g., AR glasses) that perceive the environment and initiate conversation, shifting the system from reactive to context-aware.

6. Conclusion: A Blueprint for Sophisticated AI Agent Design

The IAI model facilitates the industry's transition from "Prompt Engineering"—the trial-and-error of wording—to "Instruction Design"—the formal engineering of multimodal, structured information flows. By adopting this model, architects ensure that human agency is preserved through mediated interactions while leveraging the full power of GenAI.

Key Takeaways for the Architect

1. Referential Fidelity: Prioritize artifact-grounding (I \to A) to resolve "where" the AI should act.
2. Controllability: Use post-invocation widgets (G \to I) to allow users to steer outcomes without restarting the flow.
3. Provenance: Maintain the I \to Aug mediation link to ensure every instruction has clear human authorship.

Checklist for the Smart Reader

When encountering a new AI agent, identify the topology:

* Nodes: Locate the Human (H), Interaction (I), Text (T), Instruction Bridge (Aug), Model (G), and Artifact (A).
* Role: Is G acting as a Generator or a Clarifier?
* Timing: Is the interaction Pre-invocation (precision) or Post-invocation (exploration)?
* Graph: Map the sequence of relations. If G \to Aug exists without I or H, the design lacks human agency.

Here is the link to the paper. https://arxiv.org/abs/2510.26069 . You should attempt to access it if you find any part of the summary above to be insufficient.


