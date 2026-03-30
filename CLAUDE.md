# Game Narrative Design Pipeline — Agent Context

This is an autonomous game narrative design pipeline built on AO. It generates complete narrative packages for story-rich RPGs: world bibles, character arcs, branching quest structures, and full dialogue trees.

## What This Pipeline Does

Starting from a game concept in `config/game-concept.yaml`, the pipeline orchestrates 6 specialized agents to produce a complete narrative design document:

1. **world-builder** (Opus) — Creates the game world from scratch: geography, factions, power system, history, lore
2. **character-designer** (Opus) — Designs characters with arcs, voices, and relationship webs anchored in the world
3. **narrative-architect** (Sonnet) — Structures the branching plot: acts, quests, dependency graphs, multiple endings
4. **dialogue-writer** (Opus) — Writes full dialogue trees for every major quest and branch point
5. **lore-keeper** (Haiku) — Fast-scans all content for lore violations against the canonical index
6. **continuity-checker** (Sonnet) — Validates quest dependencies, branch coherence, arc completeness — issues advance/rework verdicts

If the continuity checker finds issues, dialogue-writing is repeated with specific notes (max 2 rework attempts).

## Directory Structure

```
game-narrative/
├── config/
│   ├── game-concept.yaml     ← START HERE — configure your game
│   └── narrative-rules.md    ← Design constraints all agents respect
├── templates/
│   ├── dialogue-tree-template.md
│   ├── character-sheet-template.md
│   └── quest-template.md
├── output/
│   ├── world-bible.md           ← World lore (written by world-builder)
│   ├── lore-index.json          ← Canonical name index (written by world-builder)
│   ├── character-profiles.md    ← Character sheets (written by character-designer)
│   ├── relationship-web.md      ← Character relationship graph
│   ├── quest-structure.md       ← Full branching quest blueprint
│   ├── quest-dependencies.json  ← Machine-readable quest graph
│   ├── branch-map.md            ← ASCII branch visualization
│   ├── dialogues/               ← One file per quest scene
│   ├── dialogue-index.json      ← Maps dialogues to quests
│   ├── lore-report.md           ← Lore validation findings
│   ├── continuity-notes.md      ← Rework instructions (if continuity fails)
│   └── final/
│       ├── narrative-package.md ← Full compiled design document
│       ├── quest-graph.md       ← Human-readable dependency graph
│       └── dialogue-script.md   ← All dialogue in quest order
└── .ao/workflows/
    ├── agents.yaml
    ├── phases.yaml
    ├── workflows.yaml
    └── mcp-servers.yaml
```

## Customizing the Game

Edit `config/game-concept.yaml` to change:
- Genre and tone
- The three competing factions
- The central power system and its rules
- The central conflict
- Numerical targets (quest count, companion count, endings)

Edit `config/narrative-rules.md` to change design constraints (max branch depth, dialogue conventions, quality standards).

## Running the Pipeline

```bash
cd examples/game-narrative
ao daemon start
ao workflow run design-narrative
```

For faster iteration without the full lore validation pass:
```bash
ao workflow run quick-design
```

For world-building and character concepting only:
```bash
ao workflow run world-only
```

## Agent Models

The pipeline deliberately routes work to different models based on cognitive task type:
- **Opus** (world-builder, character-designer, dialogue-writer): Creative generation requiring deep coherence and quality
- **Sonnet** (narrative-architect, continuity-checker): Structural analysis and logical validation
- **Haiku** (lore-keeper): High-speed reference scanning — speed is the priority here

## Key Design Decisions

- The lore-index.json is the single source of truth for all canonical names. Every agent that writes proper nouns should reference or validate against it.
- The continuity-checker uses sequential-thinking to methodically walk every validation dimension — it doesn't just do a quick read.
- Rework notes in `output/continuity-notes.md` are numbered and specific — the dialogue-writer gets exact issue descriptions, not vague feedback.
- The package-compile phase is a command phase (bash script), not an agent phase — compilation is deterministic and doesn't benefit from LLM inference.
