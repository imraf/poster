# Methods in Scaling Agent Systems

> A practical survey of methods, lessons and patterns — a hand-crafted academic poster by **Rafael Ben-Ari**, presented at **IMVC 2026**.

<p align="center">
  <a href="poster.png"><img src="poster-preview.webp" alt="Methods in Scaling Agent Systems — poster preview" width="720"></a>
</p>

<p align="center"><em>Click the preview to open the full-resolution <a href="poster.png">poster.png</a>.</em></p>

## About

This repository hosts the source and exports for a large-format research poster that surveys
the practical engineering methods, trade-offs and patterns involved in **scaling AI agent
systems** — from single agents (SAS) to multi-agent systems (MAS).

The poster is intentionally **hand-crafted** in a sketch style using
[draw.io / diagrams.net](https://www.diagrams.net/), and is published openly so the community
can read it, share it, and help improve it.

## What's inside the poster

The poster is organised into four themed sections:

- **Evaluation** — Single-Agent (SAS) and Multi-Agent (MAS) metrics, observability,
  success conditions, and continuous evaluation for detecting agent drift and looping.
- **Autonomy Reduction** — the autonomy/open-endedness spectrum, the "shift left" principle,
  information & process caching, and systematic conversion of agentic solutions into
  traditional code paths.
- **Overhead Reduction** — an architectural comparison of agent topologies (independent,
  decentralized, centralized, hybrid) with complexity metrics, task independency, and the
  orchestrator-and-experts pattern.
- **LLM Throughput** — model offloading, domain-specific SLMs, quantization, focused inference
  engines, and efficient serving (dynamic/continuous batching, prefix caching, speculative
  decoding, and horizontal/vertical scaling).

## Repository contents

| File | Description |
| --- | --- |
| `poster.drawio` | Editable source diagram (open with draw.io / diagrams.net). |
| `poster.png` | Full-resolution export (~8265 × 11808 px, print-ready B1 ≈ 700 × 1000 mm @ 300 DPI). |
| `poster-preview.webp` | Lightweight preview used in this README. |
| `.gitignore` | Ignores draw.io `*.bkp` backup files. |

## Viewing and editing

The poster source is a standard draw.io file. You can open it with any of:

- The desktop app: [draw.io Desktop](https://github.com/jgraph/drawio-desktop/releases)
- The web app: [app.diagrams.net](https://app.diagrams.net/) → **Open Existing Diagram** → `poster.drawio`
- The VS Code extension: [Draw.io Integration](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio)

The design uses a sketch style with the *Architects Daughter* font, which draw.io loads
automatically from Google Fonts.

## Contributing

Improvements are welcome — corrections, clearer explanations, new methods, better visuals, or
additional references. To contribute:

1. **Fork** this repository and create a branch for your change.
2. **Open `poster.drawio`** in draw.io (see *Viewing and editing* above).
3. **Make your edits.** Please keep the existing sketch style and *Architects Daughter* font so
   the poster stays visually consistent.
4. **Re-export the images** if your change is visual:
   - Export a full-resolution `poster.png` (*File → Export as → PNG*, 300 DPI / 3× zoom).
   - Refresh `poster-preview.webp` so the README preview stays up to date.
5. **Commit** the updated `poster.drawio` together with any regenerated images.
6. **Open a pull request** describing what you changed and why.

Prefer to suggest something without editing the diagram? Open an
[issue](https://github.com/imraf/poster/issues) describing the change, the section it applies to,
and any sources.

### Guidelines

- Keep claims accurate and, where possible, cite a source.
- Make focused, well-described pull requests rather than large unrelated changes.
- Do not commit draw.io `*.bkp` backups (they are already git-ignored).

## Reference & further reading

- Primary reference: *Towards a Science of Scaling Agent Systems* — Google Research,
  [arXiv:2512.08296](https://arxiv.org/abs/2512.08296)
- Companion write-up: [Medium article](https://medium.com/@rafaelbenari/85337d5cd9af)

## Credits

Created and hand-crafted by **Rafael Ben-Ari** for **IMVC 2026**.
If you share or reuse the poster, please keep the attribution to the author.
