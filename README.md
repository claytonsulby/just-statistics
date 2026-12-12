# just-statistics

A VS Code workspace for studying statistics with GitHub Copilot as a tutor. It has custom Copilot chat modes, prompts and instructions for MATLAB and LaTeX, so Copilot can explain a topic step by step, write and run MATLAB files, and turn prompts into LaTeX.

Active: 2025.

## What's here

| Path | What it is |
| --- | --- |
| `.github/chatmodes/` | `Matlab` and `LaTeX` chat modes for Copilot Chat |
| `.github/prompts/` | `matlab-tutor` and `latex-tutor` prompts |
| `.github/instructions/` | Rules Copilot follows for `.m`, `.tex` and PDF work |
| `matlab/` | A tiny example: `functions/add_numbers.m`, a demo and a test |
| `tex/examples/example.tex` | An example LaTeX file |
| `docs/pdfs/` | Where textbooks and PDFs go as references (empty, not committed) |
| `.vscode/` | Recommended extensions, settings and the GitHub MCP server config |

How it was used:

- Switch Copilot Chat to the `Matlab` or `LaTeX` chat mode and prompt as normal. It writes files following the instructions in `.github`.
- Copilot can't read local PDFs. Put them in `docs/pdfs` and mention one by name; Copilot uses the title to find a public table of contents and points you to the right chapters (see `.github/instructions/pdf.instructions.md`).
- Setup needs Git, VS Code with GitHub Copilot, MATLAB with the MATLAB VS Code extension, and a LaTeX install.

## Status

Archived in December 2026 in a repo cleanup.
