# DIC4 IEEE Conference Draft — Moto Touring Copilot

This paper is based on \`qpple654321/DIC3-Project-Refactor\`. External DIC4 repositories are used for **directory and submission format guidance only**.

- Compiler: **pdfLaTeX + BibTeX**.
- Document class: \`IEEEtran[conference]\`.
- Main file: \`main.tex\` at the root of this folder.
- Sections: \`sections/\`; tables: \`tables/\`; diagram: \`figures/architecture.tex\`.
- This is a **proposal-stage paper**: no new experimental results are claimed.
- The TravelPlanner 0.6% reference is from an existing benchmark, not a result of this system.
- Author fields are TODO and must be completed from the actual team roster.

## Compile on Overleaf

Upload a ZIP of the **contents** of this directory, not its containing parent folder. Set the main file to \`main.tex\`, and compiler to \`pdfLaTeX\`. BibTeX should resolve \`references.bib\`.

## Complete the coursework

1. Confirm the instructor's actual ICEIB2027 template and author policies.
2. Compile the draft in Overleaf; download \`DIC4-1-before-MCP-edit.pdf\`.
3. Register and connect \`overleaf-web-mcp@1.4.1\` to Codex.
4. Ask Codex to read \`main.tex\` **through MCP**, edit an author-block TODO, compile via MCP and download \`DIC4-2-after-MCP-edit.pdf\`.
5. Apply exactly the same author-block modification to GitHub; verify GitHub and Overleaf are in sync.
6. Share an Overleaf view-only URL, and submit the two PDFs with a brief verifiable Review.

The architecture diagram is written in native TikZ; it needs no separately uploaded binary figure. The source is version-controlled at `figures/architecture.tex`.
