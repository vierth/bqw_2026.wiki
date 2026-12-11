NB: claude generated documentation.

# Make a MetaHuman hero NPC

Use this to give a **hero NPC** (a named character the player talks to) a MetaHuman look. 5–10 minutes plus the download/assembly wait. You don't build any Blueprint logic: `NPCs/Core/BP_NPC_MetaHuman` does the work. It must already exist (made once with the [MetaHuman hero guide](../metahuman-npc.md), Parts 1–3). If it doesn't, stop and ask.

**Heroes only.** MetaHumans are expensive. Background and crowd NPCs use cheaper meshes ([design/npc-tiers.md](../../design/npc-tiers.md)). Ask the lead before adding a hero: there's a budget.

In this card `<Name>` is your character's name without spaces, e.g. `Scholar`.

## 1. Before you start

1. Close Unreal → `lore sync`.
2. If you're changing an existing NPC Blueprint, lock it.
3. Start the **Epic Games Launcher** and sign in, then open the project.

## 2. Get the MetaHuman

**A. Make a new one in the editor**

1. Content Browser → `QianlongsWorld/NPCs/Characters` → right-click → **MetaHuman** → **MetaHuman Character**. Name it `<Name>`. Double-click it.
2. Pick a preset, body, clothes and hair. Download the source textures if asked. Wait until the progress bar bottom-right is gone. **Ctrl+S**.
3. Left side → **Rig**. If it isn't rigged yet, click the button to create the full rig and wait. **Ctrl+S**.
4. Left side → **Assembly**:
   - **Pipeline**: **UE Optimized**
   - **Quality**: **Medium**
   - **Root directory**: `/Game/QianlongsWorld/NPCs/MetaHumans`
   - **Common folder** (if shown): `/Game/QianlongsWorld/NPCs/MetaHumans/Common`
   - **Name**: `<Name>_MH`
5. Click **Assemble**, wait for the notification, then **Ctrl+S** and **File → Save All**.
6. Your MetaHuman Blueprint is `NPCs/MetaHumans/<Name>_MH/BP_<Name>_MH`.

**B. Someone gave you an exported MetaHuman** (Fab, Quixel Bridge, another project)

1. It lives in `Content/MetaHumans/<Name>` with `BP_<Name>` inside, next to `Content/MetaHumans/Common`. **Don't move or rename** anything there.
2. Your MetaHuman Blueprint is `MetaHumans/<Name>/BP_<Name>`.

**Check (both):** double-click your MetaHuman Blueprint. Click **Body** → **Skeletal Mesh Asset** → magnifier: note the **body mesh**. Double-click it → **Skeleton** must be the same skeleton the other MetaHuman heroes use (ask the lead which one). Close everything **without saving**. If the skeleton is different, stop and tell the lead.

## 3. Make the NPC Blueprint

1. Content Browser → `QianlongsWorld/NPCs/Core`. Right-click **BP_NPC_MetaHuman** → **Create Child Blueprint Class**.
2. Name it `BP_<Name>NPC` (with **NPC** at the end, so it never shares a name with the MetaHuman Blueprint) and move it to `QianlongsWorld/NPCs/Characters` (drag → **Move Here**).
3. Open it → toolbar **Class Defaults** → **Profile**: the `DA_` profile for its role (see [make-a-new-npc.md](make-a-new-npc.md)). **NPC Name**: e.g. `Scholar Li (李)`.

**Already have an NPC Blueprint for this person** (child of `BP_NPC_Base`)? Open it → toolbar **Class Settings** → **Parent Class**: `BP_NPC_MetaHuman` → **Compile**. If it's named exactly like the MetaHuman Blueprint, rename it `BP_<Name>NPC`. Then go on with step 4.

## 4. Body mesh

1. **Components** → click **Mesh (CharacterMesh0) (Inherited)**.
2. Details → **Skeletal Mesh Asset**: your body mesh from step 2.
3. Details → **Anim Class**: must still be `ABP_Unarmed` (pick it again if it was cleared). Leave Location and Rotation alone.

## 5. Copy face and clothes

1. Open your MetaHuman Blueprint. In **Components**, click **Face**, then Ctrl-click every other mesh **directly under Body** (the clothes, e.g. Torso, Legs, Feet) and **LODSync** at the bottom. Not Root, not Body, nothing else.
2. **Ctrl+C**. Close it **without saving**.
3. In `BP_<Name>NPC`, click **Mesh (CharacterMesh0) (Inherited)** → **Ctrl+V**.
4. Check: Face and clothes are indented under **Mesh**, the hair under **Face**. Each pasted mesh has Location (0, 0, 0) and Rotation (0, 0, 0).
5. Click **LODSync** → **Components to Sync** → in the entry named **Body**, change the name to `CharacterMesh0`.
6. **Compile**, **Save**. The viewport shows your MetaHuman with clothes on and no grey mannequin.

## 6. Name tag height

1. Click **NameTag (Inherited)** → **Location Z**: raise it by about 15–20 until it's above the hair or hat.
2. Same for **SpeechBubble (Inherited)**.
3. **Compile**, **Save**.

## 7. Place and check

1. Place it as in [place-an-npc.md](place-an-npc.md) (drag in `BP_<Name>NPC`, set its spot or route).
2. **Play** and check:

| Check | Fix if wrong |
| --- | --- |
| It idles and walks, not stuck in an A-pose | Step 4.3 |
| Feet on the floor | In `BP_<Name>NPC` click **Mesh (CharacterMesh0) (Inherited)** → change **Location Z** by the gap (e.g. -90 → -92) |
| Clothes move with the body | Step 5.4: clothes must be directly under Mesh |
| Face moves with the head | Step 5.4: Face directly under Mesh |
| No gaps at neck or wrists when walking away | Step 5.5 |
| Pressing E shows one prompt, not two | Ask the lead (`BP_NPC_MetaHuman` should switch collision off) |
| Name tag above the head | Step 6 |

## Commit

Save All → close Unreal → `lore status --scan`: your `BP_<Name>NPC` and the whole MetaHuman (A: `NPCs/Characters/<Name>` and `NPCs/MetaHumans/<Name>_MH`; B: `MetaHumans/<Name>` and `MetaHumans/Common`). Hundreds of MB: commit all of it together, or others get missing meshes. `lore stage --scan .`, commit (`NPCs: MetaHuman <Name>`), push, release your locks.
