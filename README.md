# DVC Practice Playground (Windows)

This repository captures a minimal, practical walkthrough of Data Version Control (DVC) on Windows/PowerShell. It shows how to initialize DVC, track data, configure a local remote, push/pull data, and switch between data versions safely using Git + DVC together.

If you're new to DVC, you can clone this repo and reproduce the same steps locally.

## Visual overview

### How Git, DVC cache, and the Remote work together

```mermaid
flowchart LR
    subgraph WS["Your Workspace"]
        A["data/data.txt"]
        B[".dvc files (e.g., data/data.txt.dvc)"]
    end

    subgraph Git["Git Repository"]
        G["Commits .dvc metadata"]
    end

    subgraph Cache["Local DVC Cache"]
        C[".dvc/cache"]
    end

    subgraph Remote["Remote Storage"]
        R[("Folder on disk")]
    end

    A -- "dvc add" --> C
    C -- "creates/updates" --> B
    B -- "git add/commit" --> G
    C -- "dvc push" --> R
    R -- "dvc pull" --> C
    C -- "dvc checkout" --> A
```

Key ideas:
- Git tracks tiny .dvc files; DVC tracks the actual data blobs in cache and remote.
- Use `dvc push` to upload data blobs to the remote; `dvc pull` to restore them.
- Use `dvc checkout` after switching Git commits to sync workspace files with their hashes.

### Versioning timeline (concept)

```mermaid
timeline
  title data/data.txt versions captured by DVC
  section Edits
    v1: First version added
    v2: Second version added
    v3: Third version added
    v4: Fourth version added
    v5: Fifth version added
```

## What’s in here

- DVC initialized (`.dvc/` folder)
- One tracked data file: `data/data.txt` (tracked via `data/data.txt.dvc`)
- Local DVC remote configured (a folder on disk) and used for `dvc push`/`dvc pull`
- Multiple versions of `data/data.txt` captured via DVC

Repository structure (key items):

```
.dvc/                 # DVC project config and internal state (tracked by Git)
.dvcignore            # Patterns to ignore from DVC
.git/                 # Git repository (local)
data/
  ├─ .gitignore       # Ignore the actual data file from Git
  └─ data.txt.dvc     # Lightweight DVC metadata for the real data file
```

Notes:
- The actual content of `data/data.txt` is stored in DVC cache and in the configured remote, not in Git. Git tracks only the small `.dvc` metafile.
- The file currently contains 5 versions worth of content (lines appended over time).

### Git + DVC interaction (at a glance)

```mermaid
sequenceDiagram
  participant Dev as Developer (you)
  participant Git as Git (.dvc metadata)
  participant DVC as DVC Remote (folder)

  Dev->>Dev: Edit data/data.txt
  Dev->>Git: git status (shows .dvc change after add)
  Dev->>Dev: dvc add data/data.txt
  Note right of Dev: updates data/data.txt.dvc and the local cache
  Dev->>DVC: dvc push
  DVC-->>Dev: Stores data blob by content hash
  Dev->>Git: git add data/data.txt.dvc
  Dev->>Git: git commit -m "Track new data version"
  Dev->>Git: git checkout <older-commit> -- data/data.txt.dvc
  Dev->>Dev: dvc checkout (restores historical content)
  Dev->>DVC: dvc pull (on a fresh machine to fetch blobs)
```

## What was practiced (and how it maps to DVC concepts)

1) Initialize DVC in a Git repo
- Command: `dvc init`
- Result: `.dvc/` folder created; DVC is ready in this Git repository.

2) Track a data file with DVC
- Command: `dvc add data/data.txt`
- Result:
  - `data/data.txt` is moved into the DVC cache and linked back to your workspace.
  - `data/data.txt.dvc` metafile is created and tracked by Git.
  - `data/.gitignore` is created to keep large data out of Git.

3) Configure a local remote (folder on disk) and make it default
- Command (example with spaces in path):
  - `dvc remote add -d myremote "H:\\complete data science\\machine learning\\MLOps\\practice\\dvc data"`
- Result: DVC knows where to push/pull data; the remote name `myremote` is set as default.

4) Push data to the remote and pull it back
- Commands: `dvc push`, `dvc pull`
- Result: Binary data (from cache) is uploaded to and restored from the remote. Teammates (or a fresh workspace) can run `dvc pull` to materialize the files described by the `.dvc` metadata.

5) Create new versions of the data
- Workflow: Edit `data/data.txt` → `dvc add data/data.txt` → `dvc push` → `git add data/data.txt.dvc` → `git commit`
- Result: Each edit creates a new content hash in the `.dvc` file; DVC stores the new version in cache/remote, and Git records the reference to that version.

## Quick start: reproduce locally (PowerShell)

Make sure you have Python and Git installed. Then install DVC:

```powershell
python -m pip install --upgrade pip
python -m pip install dvc
```

Clone your fork (or local copy) of this repo and enter the folder:

```powershell
git clone <your-repo-url>
cd <cloned-folder>
```

Because this project uses a local absolute Windows path for its DVC remote, set a remote path that exists on YOUR machine (a simple empty folder is fine):

```powershell
# Create a folder anywhere on disk to act as your DVC remote storage
New-Item -ItemType Directory -Path "C:\\dvc_remote" -Force | Out-Null

# Point DVC to your remote folder and set it as default
# (You can use any folder; quoting protects spaces in paths.)
dvc remote add -d myremote "C:\\dvc_remote"
```

Pull the data referenced by the tracked `.dvc` files:

```powershell
dvc pull
```

You should now see `data/data.txt` materialized. View it:

```powershell
Get-Content .\data\data.txt
```

## Try it yourself: make and version a change

```powershell
# 1) Append a new line (create a new data version)
Add-Content .\data\data.txt "# Sixth version added"

# 2) Tell DVC the file changed (updates the .dvc metadata)
dvc add .\data\data.txt

# 3) Push the new binary content to your remote
dvc push

# 4) Commit the small .dvc metafile to Git
git add .\data\data.txt.dvc
git commit -m "Data: add sixth version"
```

Now your Git history references the new version, and the binary content sits in your DVC remote.

## Switch between data versions (Git + DVC)

```powershell
# Show history of the .dvc file
git log --oneline -- data/data.txt.dvc

# Check out a previous commit that changed the .dvc file
git checkout <commit-hash> -- data/data.txt.dvc

# Make the workspace match the checked-out .dvc pointer
dvc checkout

# Inspect the historical content
Get-Content .\data\data.txt

# Return to the latest state (assuming the default branch is master)
git checkout master -- data/data.txt.dvc
dvc checkout
```

## Simulate a fresh machine and restore from remote

```powershell
# WARNING: This deletes your local DVC cache and the workspace copy of the file
Remove-Item -Recurse -Force .\.dvc\cache\* 2>$null
Remove-Item -Force .\data\data.txt 2>$null

# Re-materialize data from the DVC remote
dvc pull

# Verify the file is back
Get-Content .\data\data.txt
```

## Exercise: Model file versioning with DVC

Follow this end-to-end exercise to practice tracking, versioning, restoring, and switching versions of a model file. These commands are for PowerShell on Windows.

```powershell
# Ensure the models folder exists
New-Item -ItemType Directory -Path models -Force | Out-Null

# Step 1: Create a model file
"Model version 1.0" | Out-File models\model.pkl
dvc add models/model.pkl
dvc push
git add models/.gitignore models/model.pkl.dvc
git commit -m "Add model v1.0"

# Step 2: Update the model
"Model version 2.0 - improved accuracy" | Out-File models\model.pkl
dvc add models/model.pkl
dvc push
git add models/model.pkl.dvc
git commit -m "Update model to v2.0"

# Step 3: Simulate another developer pulling
Remove-Item .dvc\cache\* -Recurse -Force
Remove-Item models\model.pkl
dvc pull
Get-Content models\model.pkl  # Should show v2.0

# Step 4: Switch to old version
git checkout HEAD~1 models/model.pkl.dvc
dvc checkout
Get-Content models\model.pkl  # Should show v1.0

# Step 5: Return to latest
git checkout master models/model.pkl.dvc
dvc checkout
```

## Understanding the moving parts

- Git tracks: `.dvc` files and config (small text)
- DVC tracks: the actual data content in `.dvc/cache` locally and in your configured remote
- `.dvc` files: small metadata that points to a specific content hash for the real data
- Remote: where your data blobs live (local folder, S3, Azure, GDrive, etc.)

## Create and push this repo to GitHub (from this folder)

Current branch is `master` locally. If your GitHub default is `main`, you can rename; otherwise keep `master`.

```powershell
# If this isn’t a Git repo yet (it is in this project), initialize it
git init

# Stage and commit tracked files (DVC ensures large data stays out of Git)
git add .
git commit -m "Initial DVC practice setup"

# Create an empty repo on GitHub (via the web UI), without a README
# Then connect and push (replace the URL)
git remote add origin https://github.com/<your-username>/<repo-name>.git

git push -u origin master
```

If you prefer `main` as your default branch:

```powershell
git branch -M main
git push -u origin main
```

## Common pitfalls (Windows)

- Always quote paths that contain spaces: `"H:\\path with spaces\\here"`
- Commit the `.dvc` files, not the large data file itself (Git should ignore `data/data.txt`).
- After switching Git commits that change `.dvc` files, run `dvc checkout` to sync the workspace.
- If you clone on a different machine, re-point the DVC remote to a folder that exists there:

```powershell
dvc remote modify myremote url "D:\\some_folder\\dvc_remote"
```

## Next steps (optional)

- Add more tracked files or whole folders: `dvc add path/to/folder`
- Set up a cloud remote (S3/Azure/GDrive/etc.) and run `dvc push`/`pull`
- Try simple pipelines: `dvc stage add`, `dvc repro`, `dvc dag`
- Track metrics and experiments: `dvc metrics`, `dvc exp`

---

This repo demonstrates a clean, reproducible DVC workflow on Windows using a local folder remote. Modify the remote path to one on your machine, and you can run every command above end-to-end.
