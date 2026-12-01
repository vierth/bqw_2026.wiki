NB: Claude generated documentation

# Change what an NPC says when you walk past

When the player comes within **Greet Distance**, the NPC shows a speech bubble. It says one of two things:

- **Greet Line** from its profile, or
- if the profile has a **Greetings** table: the **first row from the top** whose fact conditions fit. If no row fits, the Greet Line.

## One fixed greeting

Open the profile (`NPCs/Profiles/DA_…`) → **Greet Line** = `Tea? Fresh from Hangzhou.` → **Save**. Greet Distance must be above 0.

Every NPC using this profile changes. To change only some, make a new profile: [make-a-new-npc.md](make-a-new-npc.md).

## Greetings that change with what the player knows

1. Content Browser → `NPCs/DialogueLogic` → right-click **DT_DefaultGreetings** → **Duplicate**. Name it `DT_Greetings_<NPC>` and move it to `NPCs/Characters/Dialogue`.
2. Open it. Each row is one greeting:
   - **Line**: what the NPC says.
   - **Show If**: said only if **all** these facts are known.
   - **Hide If**: skipped if **any** of these is known.
3. **Order matters**: the most specific greeting goes at the top, a plain greeting with no conditions at the bottom. To reorder, right-click a row and use its move options, or drag it.

   | Row | Line | Show If | Hide If |
   | --- | --- | --- | --- |
   | Friend | `Back again! The usual?` | `Fact.TeaSeller.Met` | |
   | Stranger | `Tea? Fresh from Hangzhou.` | | |

4. **Save**. In the profile, **Greetings** = your table. **Save**.

Greetings only read facts; they never set them. A conversation or a fact trigger sets them ([add-a-fact.md](add-a-fact.md)).

## Test

**Play**, walk up: the bottom greeting. Do whatever sets the fact (talk, walk through the trigger), walk away and back: the top greeting.

## Commit

Lock the profile before editing it. `lore status --scan` → stage, commit, push.
