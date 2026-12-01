NB: Claude generated documentation

# Put an NPC in the world

An NPC is a body (`BP_NPC_Base`, or a ready-made child of it) plus a **profile** (`DA_…`) that says how it behaves. Some roles also need markers placed beside them.

| Profile (`NPCs/Profiles`) | Behaviour | Also needs |
| --- | --- | --- |
| `DA_Wanderer` | strolls to random nearby points | nothing |
| `DA_Shopkeeper` | stands at a post, faces one way | a **spot** (`BP_NPCSpot`) |
| `DA_Commuter` | walks a loop | a **route** (`BP_NPCRoute`) |
| `DA_WindowShopper` | visits spots tagged `Window` at random | several spots tagged `Window` |

## Before you start

- In WorldMap, lock only the actors you change. New actors are new files and need no lock.
- NPCs can only walk on the **navigation mesh**. In the viewport press **P**: walkable ground turns green. No green where you want the NPC? Ask whoever owns the level's NavMesh bounds.

## 1. Place the body

1. Content Browser → `NPCs/Core` (or a finished NPC in `NPCs/Characters`) → drag **BP_NPC_Base** into the viewport, onto green ground.
2. With it selected, **Details → Default → Profile** → pick the profile from the table above.

A wanderer is done here. Press **Play** to check.

## 2. Shopkeeper: add a spot

1. Drag **BP_NPCSpot** (`NPCs/Core`) to where the NPC should stand, on green ground.
2. Rotate it (**E**) so its **arrow** points the way the NPC should face (e.g. out over the counter).
3. Select the NPC → **Details → Home Spot** → click the **eyedropper** → click the spot in the viewport.

## 3. Commuter: add a route

1. Drag **BP_NPCRoute** (`NPCs/Core`) into the level near the NPC.
2. Click the route's line in the viewport to select a **point**, then move it (**W**). **Alt-drag** a point to add a new one after it. The route is a closed loop: the NPC goes back to the first point after the last.
3. Keep every point on green ground and away from walls.
4. Select the NPC → **Details → Route** → **eyedropper** → click the route.

## 4. Window-shopper: tag some spots

1. Place several **BP_NPCSpot**s in front of shop windows, arrows facing the window.
2. On each: **Details → Actor → Tags → +** → type `Window` (exact spelling, no spaces).
3. Place the NPC with **Profile** `DA_WindowShopper`. No Home Spot needed.

## 5. Check and save

- **Play**: the NPC moves as expected and, if its profile has a greeting, says it when you walk up.
- Stands still? Press **P** for green ground under it and its spot/route, and check Profile is set.
- **Save All**, `lore status --scan` should show only your new or changed actor files, commit (`NPCs: shopkeeper at Dashilan tea shop`), push.

Want it to have its own name, look or lines? See [Building NPCs](Building-NPCs).
