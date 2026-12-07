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

### 6.6 Get back files you deleted

Close Unreal first. A plain `lore sync main@<number>` does **not** bring deleted files back: Lore treats your deletion as your own local change and keeps it.

**Deleted, not committed yet** (`lore status --scan` lists them as deleted):

```sh
lore reset Content/QianlongsWorld/NPCs/Characters      # one folder
lore reset .                                           # everything you changed: also throws away your other unsaved edits
```

**The deletion was committed (and maybe pushed):** put the files back from a revision that still had them, then commit them again.

```sh
lore history 20 --oneline                              # find the revision before the deletion
lore reset --revision main@<number> Content/QianlongsWorld/NPCs/Characters
lore status --scan                                     # they show as added
lore stage --scan .
lore commit "Restore NPC characters deleted in main@<number+1>"
lore push
```

**Just to look at the old state** (not to keep working): `lore sync main@<number> --reset` puts every file back exactly as it was in that revision. `--reset` throws away **all** your local changes, so save anything you need first. Return with `lore sync main@LATEST`.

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
| Deleted files by mistake; `lore sync main@<number>` doesn't bring them back | Section 6.6: `lore reset <folder>` (not committed) or `lore reset --revision main@<number> <folder>` (committed). |
| Project broke after `lore sync` | Section 6: go back on your own computer with `lore sync main@<number>`, then find the bad revision. |
| A bad revision is already on `main` | Section 6.4 (one file) or 6.5 (`lore revision revert`, project lead). |
| `Disconnected from server`, `transport error` or `Connection to lores://… failed` | Section 7.1. |
| `Unable to switch branch when there is a staged state`, or you edited files on the wrong branch | Section 7.2. |
| Lore asks you to log in again | `lore login lores://<server-address>:41337` |
| Unreal opens with "missing asset" errors after a sync | Someone pushed a Blueprint without the asset it uses. Ask them to stage and push the missing file. |

### 7.1 Can't reach the server

Every command that talks to the server (`sync`, `push`, `auth info`, sometimes `stage`) fails with something like:

```
[Error] Disconnected from server
  ... gRPC connection to http://10.17.40.134:41337/ failed: transport error
```

or

```
[Warn] Connection to lores://<server-address>:41337 failed
[Error] Disconnected from server
  ... Failed to deserialize file metadata block
  ... Failed to add a node to revision tree
```

The second one appears during `lore stage`: Lore needed a piece of data from the server and couldn't get it. Your project is not damaged. Fix the connection and run the command again.

**1. Check which address your copy uses.** In the project folder:

- Mac: `cat .lore/config.toml`
- Windows: `Get-Content .lore\config.toml`

The first line is `remote_url = "…"`. It must be **exactly** the address the project lead gave you, starting with `lores://` (with an **s**: the encrypted connection). An address starting with `lore://`, or a different number such as `10.x.x.x`, is wrong: it is an old or internal address that only works on some networks.

**2. Fix a wrong address.** This version of Lore has no command for it, so edit the file:

1. Close Unreal.
2. Open the file in a text editor: Mac `open -e .lore/config.toml`, Windows `notepad .lore\config.toml`.
3. Change only the first line to `remote_url = "lores://<server-address>:41337"`, with the real address. Leave `identity = …` as it is. Save and close.
4. Run `lore auth info`. It should print your **ID** and **Name**. If it asks for a login or says there's no token, run `lore login lores://<server-address>:41337`.

**3. The address is right but it still fails: test the network.**

- Mac: `nc -z -G 3 <server-address> 41337`. It should print **succeeded**.
- Windows (PowerShell): `Test-NetConnection <server-address> -Port 41337`. It should say **TcpTestSucceeded : True**.

If the test fails, the network or your computer is blocking the connection:

- Guest and public Wi-Fi often block unusual ports. Switch to the university network, or connect with the university VPN. A phone hotspot is a quick way to check: if it works there, the Wi-Fi is the problem.
- **Windows:** Windows Firewall or antivirus may be blocking `lore.exe`. Open **Windows Security → Firewall & network protection → Allow an app through firewall** and allow `lore`.
- If the test fails for **everyone**, the server is down: tell the project lead.

If the test succeeds, it was a dropped connection. Run the failed command again.

### 7.2 Changes on the wrong branch, or "Unable to switch branch when there is a staged state"

**What happened:** you edited files while on the wrong branch (usually `main` instead of your own), maybe ran `lore sync` or `lore stage` there, and now `lore branch switch <your-branch>` says:

```
[Error] invalid arguments: Unable to switch branch when there is a staged state
```

Lore won't switch while anything is **staged** (picked for the next commit). Syncing with unsaved edits on disk can also leave **conflicts** ("Changes in conflict" in `lore status`), and those count as staged too.

**If you didn't push, nothing on the server is affected.** Only your computer needs cleaning up. If you did push to the wrong branch, stop and tell the project lead (section 6.5).

1. **Close Unreal.**
2. **Go to the project root**, the folder that holds `QianlongsWorld.uproject` and the hidden `.lore` folder:

   ```sh
   cd <path-to>/QianlongsWorld
   ls -a                          # Windows: dir -Force
   ```

   You must see `.lore` in the list. Running the next commands inside a subfolder (e.g. `Content/QianlongsWorld/Levels/<YourLevel>`) only touches that folder, which is why `lore unstage` there says **No changes unstaged**.
3. **Look at what's staged and changed:**

   ```sh
   lore status --scan
   ```

   Read the list. Files under **Changes not staged** that you made on purpose (your own Blueprints, levels) are work you may want to keep.
4. **Save anything you want to keep** outside the project. Mac:

   ```sh
   mkdir -p ~/Desktop/lore-backup
   cp Content/QianlongsWorld/<path>/BP_MyThing.uasset ~/Desktop/lore-backup/
   ```

   Windows: `mkdir $HOME\Desktop\lore-backup`, then `copy Content\QianlongsWorld\<path>\BP_MyThing.uasset $HOME\Desktop\lore-backup\`. Note where each file came from.
5. **Unstage everything:**

   ```sh
   lore unstage .
   lore status
   ```

   The staged files and **Changes in conflict** should be gone. If conflicts are still listed, run `lore unstage --force .` and check again.
6. **Preview the switch, then switch and throw away the stray edits:**

   ```sh
   lore branch switch <your-branch> --reset --dry-run
   lore branch switch <your-branch> --reset
   ```

   The dry run lists what would change without touching anything. `--reset` makes every file match your branch, which discards the edits you made on the wrong branch. That's why step 4 comes first.
7. **Check:**

   ```sh
   lore status --scan
   ```

   It should list nothing (or only work that belongs on your branch).
8. **Put back what you saved**, if it belongs on your branch: copy it from `lore-backup` into the same folder it came from, open Unreal to check it, then lock (if it's an existing shared file), stage, commit and push as in section 2.
9. **Release locks** you took on the wrong branch: `lore lock query --owner <your-name>`, then `lore lock release --branch main <file>` for each. Locks belong to a branch (section 4).

**Still stuck after step 5 or 6:** make a fresh copy instead of repairing this one. Your branch is safe on the server.

1. Clone into a **new** folder: `lore clone lores://<server-address>:41337 QianlongsWorld-fresh`, then `cd QianlongsWorld-fresh` and `lore branch switch <your-branch>`.
2. Open its `QianlongsWorld.uproject` and check your work is there.
3. Copy back anything from `lore-backup`. Delete the old folder only after the new one works.

**Avoid it next time:** run `lore status` before you start; its first line says which branch you're on. Keep the project where `lore clone` put it, not in a copied or unzipped folder (e.g. `Downloads/qianlongsworld/qianlongsworld`).
