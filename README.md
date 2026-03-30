# Game Narrative Design Pipeline

Autonomous pipeline that takes a game concept and produces a complete narrative design package — world bible, character arcs, branching quest structure, dialogue trees, and a continuity-validated final document.

## What It Does

Starting from a single YAML config file describing your game concept, this pipeline orchestrates six specialized AI agents to build everything a narrative designer would spend weeks producing:

1. A **world bible** with geography, factions, power system rules, history, and a machine-readable lore index
2. **Character profiles** with full arcs, relationship webs, and dialogue voice descriptions
3. A **branching quest structure** with act breakdowns, side quests, and a JSON dependency graph
4. **Dialogue trees** for every major quest and branch point — with player choices, skill gates, and consequence tags
5. A **lore validation report** scanning all content against the canonical index
6. A **continuity check** validating quest dependencies, branch coherence, character arc completeness — with a rework loop if issues are found
7. A **compiled narrative package** (world + characters + quests + all dialogue in one document)

## Workflow Diagram

```
                        ┌─────────────────────────────────┐
                        │         game-concept.yaml        │
                        │      (configure your game)       │
                        └────────────────┬────────────────┘
                                         │
                                         ▼
                               ┌──────────────────┐
                               │  world-building  │  ← Opus
                               │  world-bible.md  │
                               │  lore-index.json │
                               └────────┬─────────┘
                                        │
                                        ▼
                             ┌────────────────────┐
                             │  character-design  │  ← Opus
                             │  character-        │
                             │  profiles.md       │
                             │  relationship-     │
                             │  web.md            │
                             └────────┬───────────┘
                                      │
                                      ▼
                          ┌──────────────────────────┐
                          │   narrative-architecture  │  ← Sonnet
                          │   quest-structure.md      │  (+ sequential-thinking)
                          │   quest-dependencies.json │
                          │   branch-map.md           │
                          └──────────┬───────────────┘
                                     │
                    ┌────────────────┘
                    │   ▲ rework (max 2x)
                    ▼   │
           ┌──────────────────────┐
           │   dialogue-writing   │  ← Opus
           │   output/dialogues/  │
           │   dialogue-index.json│
           └──────────┬───────────┘
                      │
                      ▼
           ┌──────────────────────┐
           │   lore-validation    │  ← Haiku (fast scan)
           │   lore-report.md     │
           └──────────┬───────────┘
                      │
                      ▼
           ┌──────────────────────┐
           │  continuity-check    │  ← Sonnet
           │  (decision contract) │  (+ sequential-thinking)
           │  advance / rework    │
           └──────────┬───────────┘
                      │ advance
                      ▼
           ┌──────────────────────┐
           │   package-compile    │  ← bash command
           │   final/             │
           │   narrative-package  │
           │   quest-graph        │
           │   dialogue-script    │
           └──────────────────────┘
```

## Quick Start

```bash
# 1. Configure your game
vim examples/game-narrative/config/game-concept.yaml

# 2. Start the daemon
cd examples/game-narrative
ao daemon start

# 3. Run the full pipeline
ao workflow run design-narrative

# Watch live progress
ao daemon stream --pretty
```

### Alternate Workflows

```bash
# Rapid prototyping — no dedicated lore pass, 1 rework max
ao workflow run quick-design

# Early concepting — world bible and characters only
ao workflow run world-only
```

## Agents

| Agent | Model | Role |
|-------|-------|------|
| **world-builder** | `claude-opus-4-6` | Builds the game world: geography, factions, power system, history, lore anchors |
| **character-designer** | `claude-opus-4-6` | Designs 5-8 characters with arcs, voices, relationships, and player interaction flags |
| **narrative-architect** | `claude-sonnet-4-6` | Structures branching plot: acts, quests, dependency graphs, multiple endings |
| **dialogue-writer** | `claude-opus-4-6` | Writes full dialogue trees with player choices, gates, and consequence tags |
| **lore-keeper** | `claude-haiku-4-5` | Fast lore scan — checks every proper noun against the canonical index |
| **continuity-checker** | `claude-sonnet-4-6` | Validates quest deps, branch coherence, character arcs — issues advance/rework verdict |

## AO Features Demonstrated

| Feature | Where |
|---------|-------|
| **Multi-agent creative pipeline** | 6 agents with distinct roles across creative and analytical work |
| **Multi-model routing** | Opus for generation, Sonnet for analysis, Haiku for fast scanning — matched to cognitive task |
| **Phase routing with rework loop** | `continuity-check` routes back to `dialogue-writing` with specific notes on failure |
| **Decision contracts** | `continuity-checker` emits structured `{"verdict": "advance"|"rework", "reasoning": "..."}` |
| **Output contracts** | Every phase declares the exact files it must produce (structured JSON + markdown) |
| **Sequential-thinking MCP** | Used in `narrative-architecture` (dependency design) and `continuity-check` (systematic validation) |
| **Command phases** | `package-compile` is a bash script — deterministic compilation doesn't need LLM inference |
| **Multiple workflows** | `design-narrative` (full), `quick-design` (fast), `world-only` (concepting) |

## Output Structure

```
output/
├── world-bible.md               World lore, factions, power system, history
├── lore-index.json              Machine-readable canonical name index
├── character-profiles.md        Full character sheets (arc, voice, relationships)
├── relationship-web.md          Character relationship graph with tension dynamics
├── quest-structure.md           Branching narrative blueprint by act
├── quest-dependencies.json      Quest dependency graph for tooling integration
├── branch-map.md                ASCII visualization of all branch points
├── dialogues/
│   ├── main-act1-q1-*.md        One file per quest scene
│   └── ...
├── dialogue-index.json          Maps dialogues to quests and characters
├── lore-report.md               Lore validation findings
├── continuity-notes.md          Rework instructions (present if rework was issued)
└── final/
    ├── narrative-package.md     Full compiled design document (world + chars + quests)
    ├── quest-graph.md           Human-readable quest dependency visualization
    └── dialogue-script.md       All dialogue compiled in quest order
```

## Quest Dependency Format

```json
{
  "quests": {
    "main-act1-q1": {
      "name": "The Fractured Road",
      "act": 1,
      "type": "main",
      "prerequisites": [],
      "unlocks": ["main-act1-q2", "side-thieves-q1"],
      "blocks": [],
      "required_characters": []
    },
    "main-act2-q3": {
      "name": "The Circle's Price",
      "act": 2,
      "type": "main",
      "prerequisites": ["main-act2-q1", "main-act2-q2"],
      "unlocks": ["main-act3-q1"],
      "blocks": ["side-circle-q3"],
      "required_characters": [
        {"character": "Serana", "state": "recruited"}
      ]
    }
  }
}
```

## Dialogue Tree Format

Each dialogue scene file follows `templates/dialogue-tree-template.md`:

```markdown
# Dialogue Scene: The Archivist's Warning

**Quest**: main-act1-q2
**Location**: The Shattered Archive, Lower Valdenmoor
**Characters**: Mordecai the Archivist, Player
**Trigger condition**: Player has completed main-act1-q1

## Opening
**MORDECAI**: "You smell like the road and desperation. Good.
  I've been waiting for someone desperate enough to listen."

## Player Choices — Round 1

> **[A]** "What have you found?"
> **[B]** "Who told you I was coming?" [Requires: side-thieves-q1 complete]
> **[C]** "I don't have time for riddles." [Persuasion 2+]
```

## Requirements

- **AO daemon**: `ao daemon start`
- **MCP servers**: `@modelcontextprotocol/server-filesystem`, `@modelcontextprotocol/server-sequential-thinking` (auto-installed via npx)
- **No external API keys required** — all agents run on Claude models via AO

## Customization

Edit `config/game-concept.yaml` to change:
- Genre, tone, and world name
- The three competing factions (name, archetype, goal)
- Power system rules
- Numerical targets (quest count, companion count, endings)

Edit `config/narrative-rules.md` to adjust:
- Max branch depth
- Dialogue choice count limits
- Quality standards (minimum word counts)
- Quest naming conventions
