# Game Narrative Design Pipeline — Example Plan

## Overview
An autonomous game narrative design pipeline that takes a game concept and produces a complete narrative package: world-building bible, character arcs, dialogue trees, branching plot structure, quest dependency graphs, and lore-validated continuity across all paths. The pipeline demonstrates AO orchestrating a deeply creative yet rigorously logical process — where creative agents build narrative content and analytical agents validate that branching paths remain consistent, lore-accurate, and free of dead ends.

## Agents

| Agent | Model | Role |
|---|---|---|
| **world-builder** | `claude-opus-4-6` | Creates the game world — lore, factions, geography, magic/tech systems, history |
| **character-designer** | `claude-opus-4-6` | Designs characters with arcs, motivations, faction alignments, and relationship webs |
| **narrative-architect** | `claude-sonnet-4-6` | Structures branching plot — main quest, side quests, branch points, endings |
| **dialogue-writer** | `claude-opus-4-6` | Writes dialogue trees with player choices, NPC responses, skill checks, consequences |
| **continuity-checker** | `claude-sonnet-4-6` | Validates consistency across all branches — lore adherence, quest dependencies, dead-end detection |
| **lore-keeper** | `claude-haiku-4-5` | Fast lore validation — checks every name, place, faction reference against the world bible |

**Models used:** 3 models — Opus for creative generation (world-building, characters, dialogue), Sonnet for structural/analytical work (narrative architecture, continuity checking), Haiku for high-speed reference validation (lore checking). This demonstrates multi-model routing by cognitive task type.

## Phase Pipeline

```
world-building → character-design → narrative-architecture → dialogue-writing → lore-validation → continuity-check → package-compile
                                          ↑                                                              |
                                          └──────────────── (rework on continuity failure) ──────────────┘
```

### Phases

1. **world-building** (agent: world-builder)
   - Input: game concept from config/game-concept.yaml (genre, setting, themes, tone)
   - Build the game world: geography, factions, power systems, history, mythology, technology/magic rules
   - Define lore anchors — canonical facts that cannot be contradicted (proper nouns, dates, rules)
   - Output: `output/world-bible.md` — comprehensive world document
   - Output: `output/lore-index.json` — structured index of all canonical names, places, factions, rules (used by lore-keeper for fast validation)

2. **character-design** (agent: character-designer)
   - Read world bible and lore index
   - Design 5-8 characters: protagonist(s), antagonist(s), companions, key NPCs
   - Each character: name, faction, motivation, arc, relationship web, dialogue voice
   - Define which characters are recruitable/romanceable/killable (affects branching)
   - Map character allegiances to factions from the world bible
   - Output: `output/character-profiles.md` — detailed character sheets
   - Output: `output/relationship-web.md` — character relationship graph with tension dynamics

3. **narrative-architecture** (agent: narrative-architect)
   - Read world bible, character profiles, relationship web
   - Use sequential-thinking to design the branching narrative structure
   - Design main quest line with 3-5 acts, each with 2-4 major quests
   - Design 4-6 side quest chains that interweave with the main quest
   - Map branch points: where player choices fork the narrative
   - Define 3-4 distinct endings based on cumulative choices
   - Map quest dependencies (which quests unlock which, prerequisites, mutually exclusive paths)
   - Output: `output/quest-structure.md` — full branching narrative blueprint
   - Output: `output/quest-dependencies.json` — structured dependency graph (quest → prerequisites, unlocks, blocks)
   - Output: `output/branch-map.md` — visual map of all branch points and their consequences

4. **dialogue-writing** (agent: dialogue-writer)
   - Read ALL prior outputs: world bible, character profiles, quest structure, branch map
   - Read continuity-notes.md if it exists (feedback from continuity checker on rework)
   - Write dialogue trees for each major quest and key side quests
   - Each dialogue tree: NPC greeting → player choices → NPC responses → consequences
   - Include: skill checks, faction reputation gates, companion reactions, lore references
   - Tag every choice with its narrative consequence (which branch it pushes toward)
   - Output: `output/dialogues/` — one file per quest/scene (e.g., `act1-quest1-tavern.md`)
   - Output: `output/dialogue-index.json` — structured index mapping dialogue files to quests and characters

5. **lore-validation** (agent: lore-keeper) — FAST VALIDATION PASS
   - Read lore-index.json (canonical reference)
   - Scan ALL dialogue files, quest structure, and branch map
   - Flag every lore inconsistency: misspelled proper nouns, wrong faction names, contradicted world rules, anachronistic references
   - This is a SPEED pass — Haiku model for fast, high-volume checking
   - Output: `output/lore-report.md` — list of all lore violations found (or clean bill of health)
   - Does NOT block on its own — feeds into continuity-check

6. **continuity-check** (agent: continuity-checker) — DECISION CONTRACT
   - Read ALL outputs: world bible, character profiles, quest structure, quest dependencies, branch map, all dialogues, lore report
   - Use sequential-thinking to validate across dimensions:
     1. **Quest dependency integrity** — can every quest be reached? Are there circular dependencies? Dead ends?
     2. **Branch consistency** — do all branch paths lead to a valid ending? Does every choice have consequences?
     3. **Character arc coherence** — do character arcs resolve across all major paths? Can a recruitable character appear in scenes after they've been killed on a given path?
     4. **Lore adherence** — incorporate lore-keeper's findings
     5. **Dialogue completeness** — does every quest have dialogue? Are there missing player choice responses?
   - Verdict: `advance` (all clear) or `rework` (write issues to `output/continuity-notes.md` for dialogue-writer to address)
   - Max 2 rework attempts

7. **package-compile** (command phase)
   - Compile all outputs into a final deliverable package
   - Generate `output/final/narrative-package.md` — compiled narrative design document
   - Generate `output/final/quest-graph.md` — human-readable quest dependency visualization
   - Generate `output/final/dialogue-script.md` — all dialogue compiled in quest order
   - Print summary statistics (quest count, dialogue count, branch count, ending count)

## Workflow Routing

```yaml
# design-narrative workflow
phases:
  - world-building
  - character-design
  - narrative-architecture
  - dialogue-writing
  - lore-validation
  - continuity-check:
      on_verdict:
        rework:
          target: dialogue-writing    # writer fixes using continuity notes
        advance:
          target: package-compile
      max_rework_attempts: 2
  - package-compile
```

### Additional Workflows

**quick-design** — Skip lore validation, single continuity pass, for rapid prototyping:
```
world-building → character-design → narrative-architecture → dialogue-writing → continuity-check → package-compile
```

**world-only** — Generate just the world bible and characters (for early concepting):
```
world-building → character-design
```

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| **filesystem** | `@modelcontextprotocol/server-filesystem` | Read/write all narrative files — world bible, dialogues, quest graphs, etc. |
| **sequential-thinking** | `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for narrative architecture and continuity checking |

## Supporting Files

- `config/game-concept.yaml` — Game settings (genre, setting, themes, tone, target quest count, target ending count)
- `config/narrative-rules.md` — Narrative design constraints (max branch depth, dialogue conventions, quest naming scheme)
- `templates/dialogue-tree-template.md` — Markdown template for dialogue tree files
- `templates/character-sheet-template.md` — Template for character profile entries
- `templates/quest-template.md` — Template for quest descriptions
- `output/` — All generated narrative content
- `output/dialogues/` — Individual dialogue tree files
- `output/final/` — Compiled deliverable package

## Sample Data

- `config/game-concept.yaml` — Pre-configured with a sample concept: a dark fantasy RPG about a fractured kingdom where three factions vie for control of a dying magical source
- Demonstrates: faction-based branching, companion loyalty systems, mutually exclusive quest paths

## AO Features Demonstrated

1. **Multi-agent creative pipeline** — 6 specialized agents across creative and analytical roles, 3 different models
2. **Phase routing with rework loops** — Continuity failures send dialogue back for revision with specific notes
3. **Output contracts** — Every phase declares which files it must produce, including structured JSON for dependency graphs
4. **Decision contracts** — Continuity checker uses structured verdicts (advance/rework)
5. **Multi-model routing** — Opus for creative generation, Sonnet for structural analysis, Haiku for fast validation
6. **Sequential-thinking MCP** — Used for complex branching logic design and systematic continuity validation
7. **Command phases** — Package compilation as a scripted phase
8. **Structured data outputs** — JSON quest dependency graphs and lore indices alongside narrative markdown

## README Outline

1. One-line description
2. What it does (paragraph explaining the full pipeline)
3. Workflow diagram (ASCII art showing the phase flow with routing)
4. Quick start instructions
5. Agents table with model and role
6. The game concept configuration
7. AO features demonstrated (list with explanations)
8. Output structure (directory tree)
9. Quest dependency graph format
10. Dialogue tree format
11. Customization guide
12. Requirements
