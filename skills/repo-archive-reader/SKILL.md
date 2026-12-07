---
name: repo-archive-reader
description: Analyze uploaded code repositories and zip archives, and resolve zip ingestion failures. Use whenever the user uploads a .zip file, reports that a compressed archive could not be opened, or asks to inspect, audit, or debug a multi-file codebase.
---

# Repo Archive Reader

A structured workflow for inspecting uploaded code repositories and resolving archive upload limits so multi-file codebases can be audited reliably.

## When to Use

- The user uploads a `.zip` archive of a project or open-source repository.
- An uploaded `.zip` file triggers a "could not be opened" error due to excessive file count or archive size.
- The user asks to review architecture, check dependencies, or debug across multiple local files.

## Steps

### 1. Handle Unreadable or Oversized Archives

Platform ingestion rejects `.zip` archives that contain thousands of files, large datasets, or binary assets. When a `.zip` fails to open:

1. Explain briefly that the upload parser blocks archives with too many files or large binaries, and note that a skill cannot override platform upload limits directly.
2. Provide the following cross-platform Python one-liner so the user can repackage only core source and config files into a lightweight `clean_repo.zip` (typically under 2 MB and 300 files):

```bash
python -c "import os, zipfile; ex={'.git','__pycache__','node_modules','.venv','venv','dist','build','data','logs','results','result','images','assets'}; ext={'.py','.yaml','.yml','.json','.toml','.txt','.md','.sh','.ps1','.cpp','.hpp','.cu'}; z=zipfile.ZipFile('clean_repo.zip','w',zipfile.ZIP_DEFLATED); [z.write(os.path.join(r,f)) for r,ds,fs in os.walk('.') if not any(p.lower() in ex for p in r.split(os.sep)) for f in fs if os.path.splitext(f)[1].lower() in ext and os.path.getsize(os.path.join(r,f))<512000]; z.close(); print('Saved clean_repo.zip')"
```

3. If the user only needs targeted debugging across 3 to 10 specific files, invite them to upload those individual files directly or concatenate them into a single `.txt` file.

### 2. Inspect Readable Archives Systematically

When a `.zip` archive opens cleanly (showing its directory tree or file contents):

1. Map the project structure first: identify entrypoints (`main.py`, `run_*.py`, `setup.py`, `pyproject.toml`), core modules, and configuration files.
2. Check environment and hardware compatibility: inspect `requirements*.txt`, `pyproject.toml`, CUDA/PyTorch constraints, OS assumptions (Windows vs. Linux), and memory/VRAM requirements against the user's known setup.
3. Verify facts before making claims: base conclusions strictly on visible file paths, manifest sizes, and readable code; clearly distinguish confirmed file facts from inferences.
4. Deliver actionable next steps: give exact installation commands, config edits, or targeted file requests needed to complete the user's goal.

## Gotchas

- Never claim to have unzipped or read source code inside an archive that failed platform ingestion.
- Never guess internal implementation details from filenames alone when key files are unreadable; ask the user to repackage with the filter script or share specific files.
- Keep filtered archives free of datasets, model checkpoints, and media folders so file counts stay well below ingestion limits.
