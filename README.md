# How I build

Two working documents that show how I plan and deliver data products, and how I set up and run projects with a team of AI agents, each with one role. I used them as a guide while I work, but also to give to my agents in the planning phase to provide structure and maintain scope. 

| Document | What it is | Read it here | Interactive version |
| --- | --- | --- | --- |
| Data Product Delivery Map | How a database or data product gets delivered, from the business case to the end of hypercare: eleven phases, eight workstreams, the gate that closes each phase, tool choices with their evidence, and three worked examples. Every claim is cited. | [Markdown](data-product-delivery-map.md) | [HTML](https://voneeci.github.io/how-i-build/data-product-delivery-map.html) |
| Project Setup Checklist | Every step of a new project in order, from framing to close: what each step needs first, when to do it, who does it, and a ready prompt for the agent that does it. | [Markdown](project-setup-checklist.md) | [HTML](https://voneeci.github.io/how-i-build/project-setup-checklist.html) |

The Markdown files read straight on GitHub. The HTML files are the interactive versions: a line map with tabs and a tool filter, and a checklist with tick boxes, a project-type filter and copy buttons. The HTML links open them straight from this repository's [GitHub Pages site](https://voneeci.github.io/how-i-build/).

## The agent roles

| Role | Job |
| --- | --- |
| Wiki curator | Keeps the research wiki: ingests findings, decisions and lessons |
| Research agent | Researches with a quote, source and date on every figure; "Not found" is an allowed answer |
| Build agent | Builds one repository, slice by slice, against tests it may not change |
| Code-check agent | Reviews only the diff and the spec, runs independent checks and reports; never builds |
| Documents agent | Drafts and finishes client documents and PDFs in a house voice |
| Guardrails agent | Owns the project's rule file, hook and checks, and nothing else |
| Files and git agent | Commits, moves and deletes files, and keeps the shared rules file |
