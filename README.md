# ResearchGraph

**Visual research workspace with AI agents.**

Built for the NavUtkarsh × Leo Hackathon 2026 (Problem Statement 03: ResearchGraph).

ResearchGraph puts a researcher's papers, datasets, code, videos and notes on one interactive map. A small team of AI agents reads sources, groups them into topics, runs experiments and saves what it learns. The researcher stays in control and approves every important action.

> This is a front-end prototype. Agent activity is **simulated** (allowed by the problem statement). There is no backend and no API key.

## Live demo

Add your GitHub Pages link here after you deploy:
`https://<your-username>.github.io/<repo-name>/`

## Problem it solves

| Gap | What happens today | What ResearchGraph does |
|---|---|---|
| Organization gap | Tabs and file lists cannot show how sources, ideas and questions connect | A knowledge graph with typed nodes, topic clusters and labelled links |
| Execution gap | Time goes into setup and debugging, not the research question | Agents set up, run and fix experiments, and remember each failure and fix |

## Features

- **Graph canvas:** force-directed layout, drag nodes, pan, zoom, pinch zoom, fullscreen, dotted grid, empty-state
- **Node types:** paper, dataset, code, video, note, result, failure, question (each with its own colour)
- **Search:** recent searches and suggestions, and the graph jumps to the matching node
- **Filters:** Nodes, Links, Paper, Dataset, Code, Video and More (notes, results, failures, labels)
- **List view:** the same nodes grouped by topic
- **AI agent team:** Reader, Clusterer, Runner and a Dependency Fixer that the Controller creates when a run fails and retires when its work is done
- **Human control:** approve or reject suggested links and runs, pause or resume any agent, or pause all
- **Research memory:** every success, failure and fix is saved and linked to its experiment
- **What-if runs:** change epochs or augmentation and see why the result differs from the paper
- **Activity timeline:** timestamps and status for agent actions, research updates and map changes
- **Export:** PNG (graph image), PDF (text report) and JSON (nodes, links, memory, activity)
- **UI:** responsive layout, light and dark theme, Lucide icons

## Demo flow

1. **Add to Map:** enter a paper and a question, or click a suggested question
2. **Start agents:** sources are read and clustered. Approve the suggested links
3. **Run reproduction:** approve the run. It fails, a specialist agent fixes it and the run is retried
4. **Run what-if:** change the settings and compare with the reported result
5. **Open export:** save PNG, PDF or JSON

## Run locally

No install needed. It is a single file.

1. Download `index.html`
2. Open it in any modern browser

## Tech

- HTML, CSS and vanilla JavaScript in a single file
- SVG graph with a small custom force simulation
- Lucide icons, inlined
- Google Fonts: Schibsted Grotesk (falls back to system fonts offline)

## Project structure

```
.
├── index.html   # the full app
└── README.md
```

## Comparison with existing tools

| Tool | Strength | Gap ResearchGraph fills |
|---|---|---|
| Zotero / Mendeley | Reference management | No visual map and no experiment execution |
| Obsidian / Notion | Notes and links | Links are manual, and there are no agents that run experiments |
| Miro | Free-form canvas | No research-aware nodes, memory or agents |
| Connected Papers | Paper similarity graph | Papers only, no datasets, code or experiments |

## Limitations and next steps

- Agent runs are simulated. The next step is a Python backend (or Colab) that really runs experiments
- Real paper parsing (PDF or arXiv) and LLM-based clustering
- Saving workspaces and sharing with collaborators
- Replayable timeline of how the map evolved

## Team

Add your team name and member names here.

## License

MIT. Add a `LICENSE` file if you want to publish it openly.
