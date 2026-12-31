# FramePath v0.1.0

**Inspect media folder paths before moving projects between systems.** FramePath is the proposed PreserveFrame/R@3D PSY3NC3 path-audit mini-tool. It inventories an explicitly selected directory tree and reports filename/path portability problems, potential basename collisions, missing expected folders and unverified links, then proposes a deterministic, reversible migration mapping. **It never performs the migration.** No rename, deletion, copy, move, relink, hash-duplicate scan or automatic volume scan.

## Run from source

Python 3.10+; no third-party dependencies, no FFmpeg, no network, no installer required. Extract the source ZIP, open a terminal in the extracted directory and run:

```sh
python -m framepath --version
python -m framepath --help
python -m framepath audit "/path/to/media"
python -m framepath audit "/path/to/media" --target-root 'D:\Media' --require-folder "Day01/CameraA" --require-folder "Audio" --json "/path/outside/media/audit.json" --csv "/path/outside/media/migration.csv" --summary
```

PowerShell example:

```powershell
py -3 -m framepath audit "E:\Production" --target-root "D:\Edit\Production" --require-folder "Audio" --json "D:\Reports\audit.json" --csv "D:\Reports\migration.csv" --summary --strict
```

Use actual directories; create the output directory yourself beforehand. JSON and CSV exports are optional, must have new filenames outside the audited source tree, and are exclusively created without overwriting. Both output paths are preflighted; if a later write fails, an earlier export may remain. Output files may contain sensitive private paths and link target strings; keep them private.

- `--target-root`: hypothetical absolute Windows drive/UNC root for length simulation. FramePath **does not access or scan it**. If omitted, length uses the selected absolute source path represented with Windows separators as an approximation.
- `--max-path N`: full target length in UTF-16 code units, default 259 excluding terminating NUL (legacy Windows compatibility target). Configurable between 1 and 32766. Individual projected components must stay at or below 255 UTF-16 units.
- `--require-folder relative/path`: repeat for expected folders in the exact root-relative inventory. Slash-separated without absolute paths, navigation components or empty components. A missing folder is reported; none is created. Exact spelling/casing is checked against inventory to surface portability differences.
- `--summary`: write only counts to stdout (if no files named, use the default complete JSON output to see mapping).
- `--strict`: exit 2 if errors, unresolved paths or an incomplete scan exist. Otherwise a completed audit exits 0 even when it reports issues. Invalid input/I/O failures exit 1, interrupt exits 130.

## What it identifies

- Sibling-name collisions after Unicode NFC normalization, Unicode case-folding and trimming Windows-trailing dots/spaces.
- Repeated normalized basenames across different directories, informational only: hierarchical paths are distinct, but a flattened ingest may conflict.
- Windows-invalid characters/control codes, reserved device names (including device names with extensions and COM/LPT superscripts), trailing dots/spaces, non-NFC names, component and target path-length excess.
- Missing expected directories, including when a path is instead a link or ordinary file.
- Symlink/reparse-point targets: reads target **text** without following the link. Identifies missing lexical in-tree targets from the scanned inventory; outside-tree targets, link chains and ambiguous navigation are unverified rather than dereferenced. Symlinked directories are deliberately not traversed.

## Mapping semantics

A suggested destination preserves the relative directory hierarchy. Components are normalized/sanitized, reserved names prefixed, and collisions/path limits handled by deterministic digest suffixes and component shortening. Names already portable and unchanged receive preference in sibling allocation. Child mappings reflect any renamed ancestors. If no safe candidate fits the configured budget, the row is unresolved rather than silently flattened or omitted. Every entry has a mapping row, including unchanged entries, with explicit reasons and hypothetical target length.

JSON contains both `issues` and `migration_plan`. CSV contains the migration mapping. Its filename and reason cells deliberately contain JSON-encoded strings/arrays (parse with `json.loads`) to preserve newlines and undecodable names and prevent spreadsheet formula injection. Null destination denotes an unresolved mapping. The original relative path is retained alongside the proposed one, so the resolved mapping can be inverted; no destructive action is executed. Moving links may require separate target rewriting/review, which FramePath does **not** do.

## First-release limits

- Read-only scan of selected tree; source file contents are not read. Only directory entries and link text are inspected. Read permissions, file identity, actual filesystem capabilities, alternate data streams, backup validity, media content and remote targets are not certified.
- The collision/length model is a conservative approximation, not exact Windows, macOS, Samba, APFS, NTFS or every locale's filesystem collation. Short-name (8.3) aliases, malware/reparse subtleties, path policy, ACLs, destination's existing content and actual filesystem normalization are outside this release.
- Do not scan a tree being adversarially or concurrently changed. FramePath rejects symlinked root ancestors and uses no-follow metadata on entries; it is not a security sandbox. Mounted directories physically inside the selected tree may be scanned as part of that explicit selection.
- Unreadable directory enumeration and metadata errors appear in the report, with incomplete-scan status. Link target text is never dereferenced; external targets cannot be certified. Missing required folders use exact inventory spelling.
- CLI functional release only, no GUI, logo, icon, installer, application of the migration plan, or network/cloud service access. No existing FrameSafe/FrameProof files or user data bundled.
- Linux Python 3.12 verification completed; Windows/Linux 3.10/3.12 CI configured, but hosted checks, hardware, Mac, and actual Windows-volume testing are not claimed as passed.

## Test

```sh
python -m unittest discover -s tests -v
```

Tests cover synthetic real directory scans, collision/normalization, Windows names and UTF-16 sizing, deterministic and invertible hierarchy, link/non-follow behavior, missing expected folders, strict CLI status, export safety/roundtrip, source immutability and invalid inputs. Platform-dependent symlink/invalid-name tests skip where unavailable.

## Rights

Public availability alone does not grant an open-source license. No proprietary user assets, artwork, logo or private media are bundled. License choice and distribution terms remain with the project owner.
