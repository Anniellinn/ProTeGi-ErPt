# ProTeGi-ErPt

This repository stores execution results from ProTeGi-ErPt (Prompt Optimization with Textual Gradients and Error Patterns) framework across multiple tasks, languages, and models.

## General structure

- Task 2.1
- Task 2.2
- Task 2.3
- figures

Each Task X.Y folder is organized as follows:

1. Language:
- en
- es

2. Model:
- gemini-3-flash
- gpt-5.1
- qwen3-VL

3. Execution levels:
- level0
- levelN_expand


## What each folder type contains

### level0
Contains the base prompt run.

Inside each run (id/hash subfolder), you will find:

- prompt.txt: base prompt used for the run.
- evaluator_output.csv: evaluation result for the base prompt.

### levelN_expand
Contains the expansion/rewrite phase for iteration N.

Inside each run (id/hash subfolder), you will usually find:

- critique_output.csv: critic feedback used to build summaries of what to improve.
- rewriter_output.csv: rewritten prompt candidates generated from those summaries.


## Quick workflow overview

1. Start from a base prompt in level0.
2. Evaluate that prompt (evaluator_output.csv).
3. In each expansion iteration (levelN_expand), critiques are generated first, summarized, and then used to create rewrites.
4. In each evaluation iteration (levelN_eval),  prompts are evaluated and results are logged.

## Figures

The figures folder includes two visual references:

1. Architecture Diagram ([figures/Architecture Diagram.jpg](figures/Architecture%20Diagram.jpg))
- Shows the full ProTeGi-ErPt architecture and optimization loop: Initial Prompt -> Evaluator -> Critic -> Summarizer -> Rewriter -> candidate prompts -> beam selection -> next iteration.

2. Prompt Flow Example ([figures/Prompt Flow.jpg](figures/Prompt%20Flow.jpg))
- Shows one concrete example of the feedback flow in practice: start from an initial prompt, generate critiques from model errors, summarize those critiques into structured patterns, and then use the summary to produce rewritten prompts.
