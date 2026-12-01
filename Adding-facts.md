NB: Claude generated documentation

# Add a fact (something the game remembers)

A **fact** is a name like `Fact.Player.MetTeaSeller` that the game remembers once it's set. There is **one memory for the whole game**, not one per NPC: any NPC or feature can check any fact.

**A fact does nothing by itself.** Something has to set it, and something has to check it. Without Blueprint work, you can use:

| Sets a fact | Checks a fact |
| --- | --- |
| a conversation choice (**Sets Facts**) | a conversation choice (**Show If** / **Hide If**) |
| a conversation line (**Set Facts**) | a conversation line (**If Facts** → **Then Go To**) |
| walking into a **BP_FactTrigger** | a greeting (**Show If** / **Hide If**) |
| fast travel, for its own `Fact.Travel.*` facts | fast travel, for its own `Fact.Travel.*` facts |

Anything else that should react to a fact (a door that opens, lanterns that light) needs Blueprint logic. Ask a developer; adding the fact alone won't do it.

**Facts are not saved yet.** Every time you press Play, or start the game, it starts with no facts set.

## 1. Name it

`Fact.<Who>.<What>`, no spaces:

- about one NPC: `Fact.TeaSeller.Met`
- about the player: `Fact.Player.HeardGuardNews`
- about the world: `Fact.World.BridgeFixed`

Facts about NPCs go in the NPC fact list (section 2). Facts about the world or a game feature (travel, info points, a quest) go in that feature's own fact list (section 4). Both work the same way once they exist.

## 2. Add it to the fact list

1. `lore sync`, then lock the table: `lore lock acquire Content/QianlongsWorld/NPCs/Facts/Data/DT_NPCFactTags.uasset`.
2. Open it (Content Browser → `NPCs/Facts/Data`). **+ Add**, double-click `NewRow`, name it (e.g. `TeaSellerMet`, no dots).
3. **Tag** = `Fact.TeaSeller.Met`. **Dev Comment** = one sentence: what it means. It shows as a tooltip in every tag picker.
4. **Save**. The tag now appears in every tag picker.

Not showing up? Check dots and no spaces, save again. Still missing: restart Unreal.

Never rename or delete a fact that's already used: conversations that use it break silently. Add a new one instead.

## 3. Use it

**In a conversation or greeting:** pick it in the fields from the table at the top. Lines and choices also have **Clears Facts**, which takes a fact away again. See [write-a-conversation.md](write-a-conversation.md) and [change-greetings.md](change-greetings.md).

**When the player walks somewhere** (a fact trigger):

1. Content Browser → `NPCs/Facts/Logic` → drag **BP_FactTrigger** into the level where the player passes.
2. Scale it (**R**) so the box covers the street or doorway. It's invisible in game.
3. **Details → Default → Set Facts → +** → pick your fact. To take a fact away instead, use **Remove Facts**.

Only the player sets it off; NPCs walking through are ignored.

## 4. Facts that aren't about NPCs

All facts live in the same memory, so a world fact works in conversations, greetings and fact triggers just like an NPC fact. What differs is **which list** it goes in. Each feature keeps its own fact list as a CSV, so students working on different features never need the same file.

| Fact | List | CSV |
| --- | --- | --- |
| About an NPC or a conversation | `NPCs/Facts/Data/DT_NPCFactTags` | none (edited in Unreal, section 2) |
| Fast travel unlocks (`Fact.Travel.*`) | `Features/FastTravel/Data/DT_FactTagsTravel` | `Data/FastTravel/FactTagsTravel.csv` |
| A feature that has no list yet | **make one (4.2)** | `Data/<Feature>/FactTags<Feature>.csv` |

**Fast travel facts:** don't add them here on their own. Each one belongs to a waypoint row: follow [add-fast-travel-waypoint.md](add-fast-travel-waypoint.md), which adds both.

### 4.1 Add a fact to an existing feature list

1. `lore sync`. Lock the table, e.g. `Content/QianlongsWorld/Features/FastTravel/Data/DT_FactTagsTravel.uasset`.
2. Open the CSV (e.g. `Data/FastTravel/FactTagsTravel.csv`) in a spreadsheet or text editor and add a row:
   ```
   Name,Tag,DevComment
   Dianmen,Fact.Travel.Dianmen,The player can travel to Di'anmen
   ```
   - **Name:** the row name, no dots or spaces.
   - **Tag:** the fact. Every tag in the file starts the same way (`Fact.Travel.`).
   - **DevComment:** one sentence: what it means. Put it in double quotes if it contains a comma.
3. Save as **CSV UTF-8**.
4. In Unreal, right-click the table → **Reimport**. Open it and check your row.
5. **Save**. Commit the CSV and the table together, push, release the lock.

### 4.2 Make a fact list for a new feature

Done once per feature, by one person, **after agreeing with the developer who builds the feature**: the feature's Blueprints are what set and check these facts. Example: a feature called **Festival** with facts `Fact.Festival.*`.

**Make the CSV.**

1. Create the folder `Data/Festival/` in the project folder (next to `Content/`, not inside it).
2. Create `FactTagsFestival.csv` in it, with this header row and at least one fact:
   ```
   Name,Tag,DevComment
   LanternsLit,Fact.Festival.LanternsLit,The lanterns on the main street are lit
   ```
   Save as **CSV UTF-8**.

**Import it as a data table.**

3. In Unreal's Content Browser, create the folder `Content/QianlongsWorld/Features/Festival/Data` (right-click → **New Folder**).
4. Drag `FactTagsFestival.csv` from Finder/Explorer into that folder.
5. In the import dialog: **Import As** = `DataTable`, **Data Table Row Type** = `GameplayTagTableRow`. Click **Apply**.
6. Rename the new asset `DT_FactTagsFestival`. Open it and check the rows (Tag column filled, not empty). **Save**.

**Register it, so Unreal knows its tags.**

7. Close Unreal. Lock `Config/DefaultGameplayTags.ini` in Lore (everyone shares this file). Open Unreal again.
8. **Edit → Project Settings → Project → GameplayTags**.
9. Find **Gameplay Tag Table List** and click **+**. A new empty slot appears.
10. In the slot's dropdown, pick `DT_FactTagsFestival`.
11. Restart Unreal when asked (or close and reopen it).

**Check it.**

12. Open any tag picker, e.g. a `BP_FactTrigger`'s **Set Facts → +**. `Fact → Festival → LanternsLit` is in the list.

**Commit.** `lore status --scan` should list `Data/Festival/FactTagsFestival.csv`, `DT_FactTagsFestival`, and `Config/DefaultGameplayTags.ini`. Stage, commit (`Facts: add Festival fact list`), push, release the lock on the `.ini`.

After this, adding a fact to Festival is just 4.1.

### 4.3 Rules for every fact list

- **One tag, one list.** Don't add the same tag to two tables.
- **One start per list.** Every tag in `FactTagsFestival.csv` starts `Fact.Festival.`, so you always know where to find it.
- **Never edit rows in the table editor.** The next reimport overwrites them from the CSV.
- **Never rename or delete a tag that's in use**, as in section 2.
- **Tags missing after a reimport?** Check that the table is in the Gameplay Tag Table List, then restart Unreal.

## Test

**Play**. In the same play session (facts aren't saved), walk through the trigger or pick the answer, then talk to the NPC that checks the fact: its new answer or greeting appears.

Testing a feature fact before its Blueprint logic exists: give any NPC's greetings table a row with **Show If** = your fact. If that greeting appears after the trigger, the fact works. Remove the row afterwards.

## Commit

For a feature fact list, see 4.1 / 4.2. For an NPC fact: `lore status --scan` → DT_NPCFactTags, your conversation/greeting tables, any new trigger actor. Commit (`Facts: tea seller met`), push, release the lock on DT_NPCFactTags.
