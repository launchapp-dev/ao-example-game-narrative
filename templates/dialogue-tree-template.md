# Dialogue Scene: [Scene Name]

**Quest**: [quest-id]
**Location**: [In-world location name]
**Characters**: [List of characters present]
**Trigger condition**: [What causes this dialogue to start]
**World state requirements**: [Any quests, flags, or character states that must be true]

---

## Scene Setup

[2-3 sentences describing the atmosphere, NPC's current emotional state, and what's at stake in this conversation. This is the director's note — it tells the voice actor and animator how to play the scene before any dialogue begins.]

---

## Opening

**[NPC_NAME]**: "[Opening line — specific to this character's situation. Does NOT start with 'Greetings' or 'Well met.' Start in the middle of something.]"

---

## Player Choices — Round 1

> **[A] [Direct/assertive approach]**
> *Example: "I know what you're hiding. Tell me about the Wellspring experiments."*

**[NPC_NAME] (if A)**: "[Response. NPC is [reaction]. They reveal/conceal [information].]"

→ **Consequence**: [What changes — reputation, quest unlock, world state flag]
→ **Continues to**: Round 2-A below

---

> **[B] [Empathetic/alliance approach]**
> *Example: "You look exhausted. What have they been asking you to do?"*
> Gates: `[Requires: [NPC_NAME] Trust 2+]`

**[NPC_NAME] (if B)**: "[Response. NPC is moved/guarded/suspicious. They reveal [different information].]"

→ **Consequence**: [What changes]
→ **Continues to**: Round 2-B below

---

> **[C] [Information/tactical approach]**
> *Example: "I've spoken with the Circle. They say the Fading rate has tripled this year."*
> Gates: `[Requires: side-circle-q1 complete]`

**[NPC_NAME] (if C)**: "[Response. NPC is alarmed. This changes what they're willing to say.]"

→ **Consequence**: [What changes]
→ **Continues to**: Round 2-C below

---

> **[D] [Exit]**
> *"I'll come back when I have more information."*

**[NPC_NAME] (if D)**: "[Brief response. Leaves door open for future conversation.]"

→ **Consequence**: No immediate consequence. Dialogue can be re-initiated.

---

## Round 2-A — [NPC name in reactive state after choice A]

[Continue the dialogue tree for this branch. Repeat the choice block format. Each round of choices should feel like a natural escalation or pivot from the previous exchange.]

**[NPC_NAME]**: "[Continuation — NPC has processed what the player said and responds with new information or a counter]"

> **[A1] [...]**

> **[A2] [...]**

→ **Scene ends**: [How the conversation concludes on this path — NPC leaves, quest journal updates, new location unlocked, etc.]

---

## Round 2-B — [NPC name in reactive state after choice B]

[Continue similarly for branch B...]

---

## Round 2-C — [NPC name in reactive state after choice C]

[Continue similarly for branch C...]

---

## Scene Outcomes Summary

| Path | Information Gained | Relationship Change | Quest Effect |
|------|-------------------|---------------------|--------------|
| A | [What player learns] | [NPC disposition +/-] | [Quest flag set] |
| B | [What player learns] | [NPC disposition +/-] | [Quest flag set] |
| C | [What player learns] | [NPC disposition +/-] | [Quest flag set] |
| D (exit) | Nothing | No change | None |
