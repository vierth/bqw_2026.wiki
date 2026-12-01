NB: Claude generated documentation

# Add a fast travel destination

A destination is two things: **a row in a spreadsheet** (its name, neighbourhood and description) and **a waypoint placed in WorldMap** (where the player lands). The row name links them, e.g. `Dianmen`.

## You'll change

| File | What |
| --- | --- |
| `Data/FastTravel/FactTagsTravel.csv` + `Features/FastTravel/Data/DT_FactTagsTravel` | the unlock fact |
| `Data/FastTravel/TravelWaypoints.csv` + `Features/FastTravel/Data/DT_TravelWaypoints` | the destination |
| `Data/FastTravel/TravelNeighborhoods.csv` + `DT_TravelNeighborhoods` | only for a new neighbourhood |
| One new actor file in WorldMap | the waypoint |

Lock the `DT_` tables you'll reimport (`lore lock acquire …`). Keep the locks short: edit, reimport, push.

## 1. Pick a row name

One word, letters only, no spaces: `Dianmen`, `JingshanPark`. You'll type it in three places, spelled exactly the same.

## 2. Add the unlock fact

Open `Data/FastTravel/FactTagsTravel.csv` in a **text editor** (VS Code, Notepad, TextEdit in plain-text mode). Not Excel: it can break the Chinese characters and the quotes.

Add a line at the end:

```
Dianmen,Fact.Travel.Dianmen,The player can travel to Di'anmen
```

Make sure your line starts on a **new line**: if the last line has no line break after it, press Enter at its end first. Save as **UTF-8**.

## 3. Add the destination

Open `Data/FastTravel/TravelWaypoints.csv` and add a line:

```
Dianmen,Di'anmen Gate (地安門),Dongcheng,"North gate of the Imperial City.",False,Fact.Travel.Dianmen
```

| Column | Example | Rule |
| --- | --- | --- |
| Name | `Dianmen` | your row name |
| Title | `Di'anmen Gate (地安門)` | English (Chinese) |
| Neighborhood | `Dongcheng` | a row name from `TravelNeighborhoods.csv`, spelled exactly |
| Summary | `"North gate…"` | one sentence, in quotes if it has a comma |
| StartsUnlocked | `True` / `False` | False = the player must walk near it once first |
| UnlockFact | `Fact.Travel.Dianmen` | `Fact.Travel.` + your row name |

New neighbourhood? Add a line to `TravelNeighborhoods.csv` too: `Haidian,Haidian (海淀)`.

## 4. Reimport, in this order

In Unreal's Content Browser, `Features/FastTravel/Data`:

1. Right-click **DT_FactTagsTravel** → **Reimport**. (Facts first, or the new row's UnlockFact comes in empty.)
2. Right-click **DT_TravelNeighborhoods** → **Reimport** (only if you changed it).
3. Right-click **DT_TravelWaypoints** → **Reimport**.
4. Open DT_TravelWaypoints and check your row: **Unlock Fact** must show `Fact.Travel.Dianmen`, not None. If it's None, reimport DT_FactTagsTravel again, then DT_TravelWaypoints.

## 5. Place the waypoint

1. Open **WorldMap** and fly to the spot.
2. Toolbar mode dropdown → **Place Labels** → **Waypoint** tool (**Shift+4**).
3. In the **New Waypoint** panel: **Key** = your row (pick it from the dropdown), **Name** = Chinese, Pinyin, English. These clear after each placement.
4. **Click on the street where the player should land, and drag** toward what they should look at. Release. Click on the ground, not a roof or inside a wall.
5. A popup or **Window → Message Log → Map Check** warning means the Key is a duplicate or not a row. Fix it in **Details → Waypoint → Key**.

To move it later: **Select** tool (Shift+1), then the normal move/rotate gizmo.

## 6. Save and push

**File → Save All**, close Unreal, then `lore status --scan`. You should see the CSVs, the tables you reimported, and **one** new file under `__ExternalActors__/…/WorldMap/`. Stage, commit (`Fast travel: add Dianmen`), push, release locks.

## Test

**Play** WorldMap, press **T**, open the Fast Travel tab. Your destination is listed under its neighbourhood. If `StartsUnlocked` is False, walk to the waypoint first (or press **F8** to unlock all, if the debug key from fast-travel 7.2 is set up). Click it: the screen fades, you land at the waypoint facing the way you dragged.

Greyed-out button? Hover over it: "Not placed in this level yet" means the waypoint's **Key** is empty or wrong; "Not discovered yet" means it's still locked.

## Check

- Row name identical in FactTagsTravel.csv, TravelWaypoints.csv and the waypoint's Key.
- Neighborhood matches a neighbourhood row exactly (watch for a space before the name).
- Only one waypoint per Key.
