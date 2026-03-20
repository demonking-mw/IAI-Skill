# CodeFix: An Interactive AI-Powered Code Debugging Assistant

## Abstract

CodeFix is a development environment plugin that helps programmers identify and fix bugs in their code. The system combines a large language model with direct code editor interactions to enable targeted, context-aware debugging assistance. The user selects a suspicious code region in their editor and submits it along with a natural language description of the observed problem. CodeFix then analyzes the selected code snippet, proposes specific corrections, and highlights candidate fix locations in the editor for the developer to inspect and accept or reject.

## System Overview

### User Workflow

1. The developer is working in their code editor and encounters unexpected behavior or an error.
2. They **highlight a region of the codebase** they suspect is the source of the problem using the standard text selection gesture.
3. They type a brief natural language description of the bug (e.g., "this function returns None when the input list is empty instead of returning an empty dict").
4. They click "Analyze with CodeFix."
5. CodeFix sends both the selected code snippet and the natural language problem description to the LLM backend.
6. The LLM analyzes the code and generates a set of candidate fix locations — specific lines it believes are most likely responsible for the bug.
7. These candidate lines are **highlighted in the editor as interactive markers** (orange underlines), which the developer can click to inspect.
8. Upon clicking a marker, the developer sees an inline diff showing the proposed fix for that line.
9. The developer can **accept or reject each proposed fix** using UI buttons that appear inline.
10. Accepted fixes are automatically applied to the source file.

### Architecture

**Frontend**: VS Code extension providing the selection interface, the "Analyze" button, inline markers, and accept/reject controls.

**Backend**: API call to a fine-tuned LLM trained on bug-fix pairs. The LLM receives:
- The selected code region (extracted from the user's selection)
- The developer's natural language bug description
- File context (language, function signatures visible in the selection)

**Output**: A JSON structure listing candidate lines with proposed replacement text and confidence scores. The extension renders these as interactive markers.

## Key Design Decisions

### Why selection-based scoping?
Codebases are large. Sending the entire file to the LLM is expensive and reduces precision. By requiring the developer to select the suspicious region, we ensure the model focuses its analysis on a developer-vetted scope. The selection also signals intent — the developer is saying "look here."

### Why interactive markers instead of auto-apply?
Early prototypes automatically applied the highest-confidence fix. User studies showed this caused frustration when the fix was incorrect, as developers had to manually revert changes. Presenting candidates as interactive markers puts the developer in control of each change, reducing cognitive load from error recovery.

### Handling multi-line bugs
If the LLM identifies a bug that spans multiple lines, all affected lines receive markers and are presented as a group. The developer must accept or reject the group as a unit.

## Figures

### Figure 1: Main UI
The main editor view showing a Python function with three highlighted lines (orange underlines). A floating panel to the right lists the three candidate fix locations with confidence scores. The first candidate is expanded, showing a side-by-side diff of the current line vs. proposed fix, with "Accept" and "Reject" buttons below it.

### Figure 2: System Architecture Diagram
A block diagram showing: User (editor) → Selection + Text Input → API Request → LLM Backend → Candidate Fixes JSON → Marker Renderer → Interactive Markers → User Accept/Reject → File Write.

## Evaluation

We evaluated CodeFix on 200 bug-fixing tasks drawn from GitHub issue reports. Developers using CodeFix resolved bugs 34% faster than the baseline (no-tool) condition. The interactive marker interface was rated significantly more trustworthy than the auto-apply prototype (4.2 vs. 2.8 on a 5-point scale).
