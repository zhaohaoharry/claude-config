# CRITICAL: Math in Chat Responses

This rule applies to ALL projects that have a `latex\` folder.

**NEVER display raw LaTeX math (`$...$` or `$$...$$`) in chat text.**

When a response would contain math equations:
1. Create `latex\answers\` folder if it does not exist.
2. Write the full answer (text + equations) into a **descriptively named file** under `latex\answers\`, e.g. `latex\answers\answer_mobius_triple.tex`. Use short, informative names — no dates or timestamps.
3. Use the house format: `\documentclass[letterpaper,11pt,leqno]{article}` with `\usepackage{paper}`, copying the user's `paper.sty` next to the file (from the project's `latex\`, else `D:\0.AI\Research\Water and Crop\latex\paper.sty`). Never the bare article look. See "Explanatory PDFs" below.
4. Compile with `pdflatex -interaction=nonstopmode <filename>.tex` (two passes for cross-references).
5. Tell the user: "The compiled answer is in `latex/answers/<filename>.pdf`."

**Never overwrite a previous answer file.** Each answer is a separate file that persists.

**No exceptions.** Even short inline formulas like `$x_i^*$` are unreadable in the terminal. Compile everything.

If the response is ONLY creating/editing a `.tex` file (not explaining math in chat), this rule does not apply — the equations live in the file itself.

## Explanatory PDFs must be self-contained (user, 2026-12-19)

Applies to every PDF written to explain something to the user (derivations, methods, checks), in all projects.

- **Format:** the user's `paper.sty` (step 3). Check the rendered pages before handing the PDF over.
- **Include the paper's setup.** Restate the full mathematical setup the argument uses: a notation table, the model, the assumptions (with their meaning in words) and the existing algorithm or estimator, in the paper's own notation. The user should never have to open the paper to follow or confirm the note. Read the manuscript source first; do not restate it from memory.
- **Every step shown.** Assume the reader has not read the paper. Show each algebraic step and say what was used; define each term at first use; avoid "it follows that" jumps.
- **Work one small numerical example through the whole note,** with the numbers produced by a saved script.
- Reference example: `D:\0.AI\Research\PLEI\latex\answers\pull_estimator_derivation_2.tex`.
