# Henry Z (`@byhenryz`)

Building **local-first, deterministic tools** for empirical research, privacy-preserving data workflows, and AI agents (TypeScript · MCP · CLI · Browser).

---

## Featured Project

### [LabLint](https://github.com/byhenryz/lablint) — Local-First Linter for Empirical Papers & Research Datasets

[![Live Workbench](https://img.shields.io/badge/Live%20Workbench-0%20Uploads-059669?style=flat-square)](https://byhenryz.github.io/lablint/)
[![TypeScript](https://img.shields.io/badge/Core-100%25%20TypeScript-3178c6?style=flat-square)](https://github.com/byhenryz/lablint/tree/main/src/core)
[![MCP](https://img.shields.io/badge/MCP-7%20Local%20Tools-7c3aed?style=flat-square)](https://github.com/byhenryz/lablint#privacy-boundary-for-ai-workflows)
[![License](https://img.shields.io/badge/License-Apache--2.0-64748b?style=flat-square)](https://github.com/byhenryz/lablint/blob/main/LICENSE)

Four zero-dependency deterministic engines delivered as an **Executable AI Agent Skill** (Claude Code · Codex · Cursor), **7-Tool Local MCP Server**, **CLI**, and **100% Local Browser Workbench**:

| Module | What It Solves |
| --- | --- |
| **01. Paper Stat Audit (`statcheck`)** | Verifies $t, F, \chi^2, z, r$ & $p$-values in `.pdf`, `.docx`, `.tex`, `.md`, `.csv` with exact `[p_lo, p_hi]` rounding bounds and catches $\alpha$-crossing `DecisionError`s |
| **02. SPSS Local Reader (`spss`)** | Parses `.sav` / `.zsav` binary dictionaries, value labels, descriptive stats (`Mean ± SD`), and missingness locally without IBM SPSS or cloud uploads |
| **03. Privacy Anonymizer (`kanon`)** | Auto-infers privacy schemas and runs deterministic Mondrian $k$-anonymity / $l$-diversity / $t$-closeness with independent row-by-row verification |
| **04. Exact Table Rounding (`tabround`)** | Solves $L_1$-optimal 2D controlled rounding via `BigInt` network flow so rounded rows & columns sum cleanly to `100.00%`, with 1-click LaTeX `booktabs` export |

> Try it directly in your browser with zero uploads: **[byhenryz.github.io/lablint](https://byhenryz.github.io/lablint/)**

---

## Focus Areas

- **Deterministic Verification for AI Workflows** — pairing LLM agents (MCP & Agent Skills) with exact math, parsers, and verifiers so agents never hallucinate numbers or leak sensitive data.
- **Privacy-First Local Computation** — zero-upload browser workbenches and local CLIs for clinical, psychology, and empirical datasets.
- **Languages & Tooling** — `TypeScript` · `Node.js` · `Vite` · `MCP` · `LaTeX` · `Statistical Computing`

---

## More Repositories

- **[byhenryz/lablint](https://github.com/byhenryz/lablint)** — Local-first research rigor & privacy linter (Skill + MCP + CLI + Web)
- **[byhenryz/moonrules](https://github.com/byhenryz/moonrules)** — Rule engine & interactive demo ([Live Demo](https://byhenryz.github.io/moonrules/))
