We will be using [Lore](https://lore.org/) for version control. It is experimental, so we may run into hicups, but overall it should be fine. Please install it on your computer. This is what will allow us to easily share a single project and keep things in sync.

# Lore installation
Follow the instructions on this website: [Quickstart](https://epicgames.github.io/lore/tutorials/quickstart/)

You will need to run the commands to set up lore either with the terminal (Macintosh/Linux) or with PowerShell (Windows)

Do not worry about setting up your own persistent server, we will be using a shared server available only on Princeton's network.

# Lore basic use
After you have installed the Lore CLI, then you can pull from the class repository to get the current status of the project.

lore clone lore://[ipadress]/qianlongsworld qianlongsworld-myname --use-shared-store

Create a .loreignore file and save it in the project's root folder. This should ignore .DS_Store, Binaries/, Build/, DerivedDataCache/, Intermediate/,Saved/, *.pdb, *.ilk

NB: From here this is Claude generated documentation

# Lore basics for Qianlong's World

The everyday commands for getting the project, saving your work to the server, and merging a dev branch into `main`. Commands are typed in **Terminal** (Mac) or **PowerShell** (Windows), from inside the project folder (the one with `QianlongsWorld.uproject`).

Checked against `lore 0.12`. Run `lore <command> --help` for every option.

## Words you need

| Word | Meaning |
| --- | --- |
| **Repository** | The project as stored on the office server. |
| **Branch** | A separate line of work. `main` is the shared, working game. A dev branch (e.g. `dev-market`) is where you try something without breaking `main`. |
| **Revision** | One saved snapshot of the project (one commit). |
| **Sync** | Download the latest revisions from the server to your copy. |
| **Stage → Commit → Push** | Pick the changed files → save them as a revision on your computer → send that revision to the server. Nobody sees your work until you push. |
| **Lock** | Claim a file so nobody else edits it while you work. Unreal assets (`.uasset`, `.umap`) are binary and **cannot be merged**, so lock them before editing. |

## 1. First time: log in and get the project

```sh
lore login lores://<server-address>:41337
lore clone lores://<server-address>:41337 QianlongsWorld
cd QianlongsWorld
```

Ask the project lead for the server address. `login` opens a browser to sign in; it only has to be done once per computer. Then open `QianlongsWorld.uproject`. The first open compiles shaders and takes a while.

Never add `Binaries/`, `Build/`, `DerivedDataCache/`, `Intermediate/` or `Saved/`. They are listed in `.loreignore`, so Lore skips them already.

## 2. Every work session

```mermaid
flowchart LR
  a["Close Unreal"] --> b["lore sync"]
  b --> c["lore lock acquire &lt;files&gt;"]
  c --> d["Open Unreal, work, Save All"]
  d --> e["Close Unreal"]
  e --> f["lore status --scan"]
  f --> g["lore stage --scan ."]
  g --> h["lore commit &quot;message&quot;"]
  h --> i["lore push"]
  i --> j["lore lock release &lt;files&gt;"]
```

1. **Close Unreal, then sync.** Unreal keeps files open, so sync with the editor closed.
   ```sh
   lore sync
   ```
2. **Lock what you will edit.** Use the paths of the actual files on disk:
   ```sh
   lore lock acquire Content/QianlongsWorld/NPCs/Core/BP_NPC_Base.uasset
   lore lock status  Content/QianlongsWorld/NPCs/Core/BP_NPC_Base.uasset
   ```
   If someone else holds the lock, don't edit the file. Ask them, or pick other work.
   - **WorldMap:** the map uses One File Per Actor, so each placed actor is its own file under `Content/__ExternalActors__/QianlongsWorld/Levels/WorldMap/`. Lock only the actors you move or change, not the whole map. Only lock `WorldMap.umap` itself when you change World Settings or the map's level properties.
   - **Data tables:** edit the CSV in `Data/<Feature>/`, reimport, then commit and push within a few minutes so the lock is short.
3. **Work in Unreal**, then **File → Save All** and close the editor.
4. **See what changed.** Unreal doesn't tell Lore when it saves files, so always use `--scan`:
   ```sh
   lore status --scan
   ```
   Check that the list contains only what you meant to change. Undo a file you didn't mean to change:
   ```sh
   lore reset Content/QianlongsWorld/UI/HUD/Compass/WBP_Compass.uasset
   ```
5. **Stage, commit, push.**
   ```sh
   lore stage --scan .
   lore commit "Market: add tea seller NPC and spot"
   lore push
   ```
   If `push` says the branch has moved on, someone pushed first. Run `lore sync`, then `lore push` again.
6. **Release your locks.**
   ```sh
   lore lock release Content/QianlongsWorld/NPCs/Core/BP_NPC_Base.uasset
   ```
   Check whether you still hold any: `lore lock query --owner <your-name>`.

**Good commit messages** say which area and what changed: `Doors: BP_GateDoors finds HutongLayout leaves`. Not `stuff` or `fix`.

## 3. Looking around

```sh
lore status                 # what is staged / marked changed
lore history 10 --oneline   # the last 10 revisions on this branch
lore branch list            # all branches
lore branch info            # which branch you are on
lore diff Data/Info/InfoEntries.csv   # text changes to a file (CSV, ini)
```

## 4. Working on a dev branch

Use a dev branch for anything that may take more than a day or might break `main`: a new system, a big Blueprint rework, an experiment.

```sh
lore sync main@LATEST                 # start from the latest main
lore branch create dev-market         # make the branch (you're switched onto it)
lore branch info                      # check you're on dev-market
```

If `branch info` still says `main`, switch: `lore branch switch dev-market`.

Work exactly as in section 2 (lock, save, scan, stage, commit, push). `lore push` on a dev branch sends it to the server without touching `main`.

**Locks belong to a branch.** A lock taken on `dev-market` doesn't stop someone editing the same file on `main`. Before you change a shared asset on a dev branch, lock it on main as well (`lore lock acquire --branch main <file>`), or tell the team. Otherwise the merge will have a conflict that nobody can merge by hand.

To move between branches, close Unreal and:
```sh
lore branch switch main
lore branch switch dev-market
```

## 5. Merging a dev branch into main

Do this with Unreal closed and everything on the dev branch committed and pushed (`lore status --scan` lists nothing).

```mermaid
flowchart LR
  a["dev branch: commit + push"] --> b["lore branch switch main"]
  b --> c["lore sync"]
  c --> d["lore branch merge dev-market"]
  d --> e{"Conflicts?"}
  e -- "no" --> g["Open Unreal, test"]
  e -- "yes" --> f["resolve mine / theirs per file"]
  f --> f2["lore commit"]
  f2 --> g
  g --> h["lore push"]
```

1. **Switch to main and get it up to date.**
   ```sh
   lore branch switch main
   lore sync
   ```
2. **Merge the dev branch in.**
   ```sh
   lore branch merge dev-market --message "Merge dev-market: tea market NPCs"
   ```
   With no conflicts, Lore commits the merge for you. Go to step 4.
3. **If there are conflicts**, Lore lists the files that changed on both branches.
   - **`.uasset` / `.umap` files can't be combined.** For each one, pick one side:
     ```sh
     lore branch merge resolve theirs Content/QianlongsWorld/NPCs/Core/BP_NPC_Base.uasset   # keep the dev-branch version
     lore branch merge resolve mine   Content/QianlongsWorld/Core/BP_GameMode.uasset        # keep main's version
     ```
     If you need changes from both, keep one side, then redo the other side's change by hand in Unreal after the merge.
   - **Text files** (CSV, `.ini`) can be edited: open the file, fix the marked sections, then mark it resolved:
     ```sh
     lore branch merge resolve Data/Info/InfoEntries.csv
     ```
   - When every file is resolved, commit the merge:
     ```sh
     lore commit "Merge dev-market into main"
     ```
   - **Stuck?** Undo the whole merge and ask for help: `lore branch merge abort`.
4. **Test before pushing.** Open Unreal on `main`, check that it compiles with no Blueprint errors (Message Log), and play the levels the dev branch touched.
5. **Push.**
   ```sh
   lore push
   ```
6. Tell the team `main` has moved, so they `lore sync`. If the dev branch is finished, archive it: `lore branch archive dev-market`.

**Shortcut** if you're sure there are no conflicts: from the dev branch, `lore branch merge into main "Merge dev-market into main"` merges the current branch into `main` without switching. Use the long route above when in doubt; it lets you test before pushing.

## 6. Going back to an earlier version

Use this when the project worked before a `lore sync` and is broken after it: Blueprint compile errors, missing assets, a level that won't open, a crash at Play.

```mermaid
flowchart TD
  a["Broken after lore sync"] --> b["Close Unreal"]
  b --> c["lore status --scan:<br/>save your own unpushed work"]
  c --> d["lore history 20 --oneline:<br/>find the last good revision"]
  d --> e["lore sync main@&lt;good&gt;"]
  e --> f{"Works again?"}
  f -- "no" --> d
  f -- "yes" --> g["Find the bad revision,<br/>tell its author + project lead"]
  g --> h{"Fix for everyone?"}
  h -- "one file" --> i["6.4 reset that file"]
  h -- "whole revision" --> j["6.5 revert the revision"]
  h -- "author fixes it" --> k["lore sync main@LATEST later"]
```

### 6.1 First: keep your own work safe

1. Close Unreal.
2. Run `lore status --scan`.
   - **The list is empty:** go to 6.2.
   - **It lists files you changed and haven't pushed yet:** those changes are not on the server, and going back can overwrite them. If they have nothing to do with the problem, commit and push them first (section 2, steps 5–6). If you're not sure, copy them to a folder outside the project and ask the project lead before going on.

### 6.2 Go back on your computer only

This changes only your copy. The server and everyone else's copies stay as they are.

1. List the recent revisions on `main`, newest first:
   ```sh
   lore history 20 --oneline
   ```
   Each line is one revision: its number or hash, who made it, and the message. Find the last one before your sync. It's usually the revision just below the ones you hadn't seen before.
2. See what a revision changed (use a number or hash from the list):
   ```sh
   lore revision info main@<number> --delta
   ```
3. Go back to the last good revision. Check first with `--dry-run`, then run it for real:
   ```sh
   lore sync main@<number> --dry-run
   lore sync main@<number>
   ```
4. Open Unreal and test. If it's still broken, close Unreal and sync to an older revision.

**While you're on an old revision, don't commit or push.** Use it to keep playing, testing or showing the project. Your copy is behind `main`, so any commit you make there will clash with the newer revisions. To get back to the newest `main`:

```sh
lore sync main@LATEST
```

### 6.3 Find the bad revision and tell someone

The first revision after your good one that brings the problem back is the bad one. Sync forward one revision at a time (`lore sync main@<next number>`) and test each one until the problem comes back. Then send its author and the project lead:

- the revision number and message,
- the error, as shown in Message Log or the crash window (a screenshot is fine),
- the output of `lore revision info main@<number> --delta`.

Often the fix is small, such as the author pushing a file they forgot. In that case, wait for their fix and then `lore sync main@LATEST`. Only go on to 6.4 or 6.5 if the project lead agrees.

### 6.4 Fix for everyone: put one file back

Use this when one asset broke. For example, a Blueprint that was saved with errors.

1. `lore sync main@LATEST` (you have to be on the newest `main`).
2. Lock the file: `lore lock acquire <file>`.
3. Put it back to how it was in the good revision:
   ```sh
   lore reset --revision main@<good number> Content/QianlongsWorld/NPCs/Core/BP_NPC_Base.uasset
   ```
4. Open Unreal and test.
5. Close Unreal. Then commit, push and release the lock as in section 2. Write which revision you went back to in the message: `Revert BP_NPC_Base to main@<number> (compile errors)`.

### 6.5 Fix for everyone: undo a whole revision

Only the project lead does this, or someone they ask. It makes a **new** revision that undoes the bad one. History stays complete, and the author's work can be redone later.

1. `lore sync main@LATEST`, then check that `lore status --scan` lists nothing.
2. Undo the revision:
   ```sh
   lore revision revert main@<bad number> --message "Revert main@<bad number>: breaks WorldMap"
   ```
   - **No conflicts:** Lore commits the undo for you.
   - **Conflicts:** a later revision changed the same files. Resolve them the same way as in a merge (section 5, step 3), using `lore revision revert resolve …`, then `lore commit`. Stuck? Run `lore revision revert abort`.
3. Open Unreal and test. Then run `lore push` and tell the team to `lore sync`.

Don't use `lore revision restore`. It makes the old revision the newest one and throws away **every** revision after it, including other students' good work.

## 7. When things go wrong

| Problem | Fix |
| --- | --- |
| `status` shows nothing although you saved in Unreal | Use `lore status --scan`. Without `--scan`, Lore only lists files it was told about. |
| `sync` fails or files are "in use" | Close Unreal (and any running game) and try again. |
| `push` rejected: branch moved | `lore sync`, then `lore push`. If the sync reports a conflict, someone edited a file you didn't lock: treat it like step 5.3. |
| You changed a file without locking it, and it's locked by someone else | Don't push it. `lore reset <file>` to throw your change away, and redo it later. |
| Unreal asks to rebuild missing modules (HutongLayout, PlaceLabels) after a sync | A plugin was updated. Don't go back to an earlier version for this: click **No** and ask the project lead for the rebuilt plugin. |
| You committed something wrong (not pushed yet) | `lore reset --revision <earlier-revision> <file>`, then commit again. |
| Project broke after `lore sync` | Section 6: go back on your own computer with `lore sync main@<number>`, then find the bad revision. |
| A bad revision is already on `main` | Section 6.4 (one file) or 6.5 (`lore revision revert`, project lead). |
| Lore asks you to log in again | `lore login lores://<server-address>:41337` |
| Unreal opens with "missing asset" errors after a sync | Someone pushed a Blueprint without the asset it uses. Ask them to stage and push the missing file. |


