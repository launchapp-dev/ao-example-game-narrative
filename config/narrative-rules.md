# Narrative Design Rules

These constraints apply to all agents in the game-narrative pipeline. They ensure quality, playability, and consistency across the generated content.

## Quest Design Rules

- **Max branch depth**: No branch path may be more than 4 decisions deep before converging or reaching an ending. Deeper trees become unmanageable.
- **Dead-end prohibition**: Every branch path must lead to a valid scene or ending. A branch cannot simply stop.
- **Mutual exclusivity limit**: At most 3 pairs of mutually exclusive quests per playthrough. More than this feels punishing.
- **Quest naming convention**: All quest IDs use kebab-case with prefix: `main-act<N>-q<N>` for main quests, `side-<chain>-q<N>` for side quests. Example: `main-act2-q1`, `side-thieves-q2`.
- **Act structure**: Each act must end with a climactic quest that forces a significant player choice or revelation.

## Dialogue Conventions

- **Choice count**: Player choices should be 2-4 per dialogue node. Never more than 4 — analysis paralysis is real.
- **No "nice/mean/neutral"**: Choices must reflect different values, strategies, or information states — not just tone.
- **Skill check format**: `[Skill Name N+]` where N is the minimum stat. Example: `[Persuasion 3+]`, `[Wellspring Sensitivity 2+]`.
- **Faction gate format**: `[Requires: <faction> <standing>]`. Standings: Neutral, Allied, Champion. Example: `[Requires: Wellborn Circle Allied]`.
- **Quest gate format**: `[Requires: <quest-id> complete]`. Example: `[Requires: main-act1-q2 complete]`.
- **Consequence tags**: Every player choice must have a `→ Consequence:` note explaining its narrative effect.
- **Voice rule**: Every NPC should sound distinct. Avoid generic "Yes, traveler..." openings. Start with something specific to that character's situation.

## Character Rules

- **No cardboard villains**: Every antagonist must have a comprehensible motivation. "Power for its own sake" is not sufficient.
- **Arc completeness**: Every named character must have a resolution in every major ending path — even if that resolution is a brief mention of their fate.
- **Death permanence**: If a character can be killed by the player, they cannot appear alive in subsequent scenes on that playthrough. Flag all character appearances with `required_characters`.
- **Companion maximum**: 3 companions maximum. More than this is logistically untenable for arc tracking.

## Lore Rules

- **Proper noun register**: All proper nouns (names, places, factions, artifacts) established in the world bible are canonical and must be spelled exactly as written in lore-index.json.
- **Power system integrity**: No scene may depict magic working in a way that contradicts the power system rules in game-concept.yaml or the world bible. If a character needs to do something "impossible," explain how they get around the rules — don't just ignore them.
- **Timeline consistency**: Events referenced in dialogue must match the historical timeline in the world bible. No character may reference events that haven't happened in their frame of reference.

## Output Quality Standards

- **World bible length**: Minimum 1500 words. Shorter than this is insufficient for a game world.
- **Character profiles**: Each character sheet minimum 300 words. Shallow profiles produce shallow dialogue.
- **Dialogue scene length**: Each scene minimum 200 words. Scenes with only one exchange are not scenes — they are stage directions.
- **No Lorem Ipsum**: Under no circumstances use placeholder text. If content cannot be written completely, leave a clearly marked TODO — but this should not happen.
