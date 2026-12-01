NB: Claude generated documentation

# Give an NPC a conversation

A conversation is a **data table**: each row is one thing the NPC says, plus the answers the player can click. The player walks up, sees **Press E to talk**, and presses **E**.

## 1. Plan it on paper

Draw it as a tree first. Every box is a row with a one-word name:

```text
Start  "Tea? Fresh from Hangzhou."
├── "What kinds do you have?"   → Kinds   "Longjing, and a little Pu'er."
│                                          └── "Something else…"  → Start
├── "Where is the Drum Tower?"  → Way     "North, up the main street."
└── "No, thank you."            → (ends)
```

## 2. Make the table

1. Content Browser → `NPCs/Templates` → right-click **DT_Dialogue_Template** → **Duplicate**. (Don't edit the template itself.)
2. Name the copy `DT_Dialogue_<NPC>`, e.g. `DT_Dialogue_TeaSeller`, and drag it into `NPCs/Characters/Dialogue` → **Move Here**.
3. Double-click it. The top panel lists rows; the **Row Editor** below edits the selected row. It already has a row named **Start**: the conversation opens there.

## 3. Write the rows

For each box in your tree:

1. **+ Add** (toolbar). Double-click `NewRow`, type the row name (`Kinds`), **Enter**. No spaces; exact spelling.
2. **Line**: what the NPC says.
3. For each answer: **Choices → +**, open the new entry with its arrow, fill in:
   - **Choice Text**: what the player clicks.
   - **Next Row**: the row it leads to. Leave it **None** to end the conversation.

A row with no Choices gets an automatic **Goodbye.** button.

**Text rule:** English first, Chinese only beside it: `Longjing (龍井) and a little Pu'er (普洱).`

**Save.**

## 4. Give it to the NPC

Open the NPC's profile in `NPCs/Profiles` (make your own first, [make-a-new-npc.md](make-a-new-npc.md), if the profile is shared with other NPCs):

- **Dialogue** = your table.
- **Start Row** = `Start` (leave as is).
- **Greet Distance** above 0 (e.g. 300), or the player never gets the **Press E to talk** prompt.

**Save.**

## 5. Test

**Play**, walk up, press **E**. Click through every answer: each must lead somewhere or end.

- Answer does nothing / conversation closes early: its **Next Row** is misspelled.
- No prompt: Dialogue not set in the profile, or Greet Distance is 0.

## Optional: answers that depend on memory

Each row and answer has fact fields (Gameplay Tags). Make the fact first: [add-a-fact.md](add-a-fact.md).

| On an answer | Does |
| --- | --- |
| **Show If** | answer appears only if all these facts are known |
| **Hide If** | answer disappears if any of these is known |
| **Sets Facts** | clicking it remembers these facts |
| **Clears Facts** | clicking it forgets these facts |

| On a row | Does |
| --- | --- |
| **Set Facts** | showing the line remembers these facts |
| **Clears Facts** | showing the line forgets these facts |
| **If Facts** + **Then Go To** | if all those facts are known, show the row named in Then Go To instead |

Patterns:

- **Ask once:** answer with Hide If `X` and Sets Facts `X`.
- **Returning player:** Start has Set Facts `Fact.TeaSeller.Met`, If Facts `Fact.TeaSeller.Met`, Then Go To `Welcome`. Loop "something else" answers back to a menu row, not to Start.
- **Pass news on:** one NPC's answer Sets Facts `Fact.Player.HeardNews`; another NPC's answer has Show If `Fact.Player.HeardNews`.

## Commit

Lock nothing new (your table is new). If you changed an existing profile, lock it first. `lore status --scan` → stage, commit (`Dialogue: tea seller`), push.
