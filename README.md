# winox-mftree

Winox Tree and its command-line utility, `mftree`, analyze NTFS volumes on Windows. The CLI is a fast scanner. It reads and parses the `$MFT` (Master File Table) directly instead of walking directories with `FindFirstFile`/`FindNextFile`, so a full scan of a volume with millions of files takes a couple of seconds.

![mftree --top 10 on a system volume](docs/demo.gif)

On the author's machine (NVMe SSD, ~3.5M MFT records, ~2.4M named entries) a full scan takes about 1.6 s with ~270 MB peak RAM. Your numbers will vary with the disk and the system state; run with `--benchmark` to see per-stage timings.

## Features

- Top-N largest files and folders (folder sizes include everything nested)
- Directory tree from any folder, up to the full tree of the volume
- Volume summary (`--summary`): size, used, free, counts, top root folders
- One-pass overview (`--overview`): summary, top root entries, largest folders and largest files in a single scan
- Search by name (case-insensitive regex, falls back to substring)
- Duplicate candidates grouped by file size
- Filters: `--min-size`, `--exclude` (glob, regex, name or path prefix), `--exclude-meta`
- Script-friendly: table, JSON (pretty or `--json-compact`) or CSV; only data on stdout, messages on stderr, distinct exit codes

## Requirements

- Windows with an NTFS volume
- An **elevated** shell (Run as administrator): raw volume access needs it. Without elevation the tool prints an error and exits with code 1.
- Rust (edition 2021) to build from source

## Winox Tree

Download [winox-tree.exe](https://github.com/winox-tools/mftree/releases/latest/download/winox-tree.exe) and run it directly. The [offline ZIP](https://github.com/winox-tools/mftree/releases/latest/download/winox-tree-windows-x64.zip) includes the mftree CLI. Keep both executables in the same folder after extracting.

## Build

```powershell
cargo build --release
```

The binary is `target\release\mftree.exe`.

## Usage

```powershell
# 20 largest files on C:
mftree.exe C:

# 20 largest folders (including nested content)
mftree.exe C: --dirs

# tree from a folder, 3 levels deep, 10 largest children per level
mftree.exe C: --tree C:\Users --depth 3 -t 10

# the whole tree of the volume, written to a file
mftree.exe C: --tree C:\ --full -o tree.txt

# search by regex, JSON output
mftree.exe C: -s "\.vhdx?$" -t 100 --format json -o found.json

# duplicate candidates by size
mftree.exe C: -d -t 30

# per-stage timings and peak RAM (printed to stderr)
mftree.exe C: --benchmark
```

| Option | Description |
|---|---|
| `-t, --top <N>`, `--limit <N>` | Number of results (default 20); children per level with `--tree`; groups with `-d` |
| `--dirs` | Largest folders |
| `--summary` | Volume summary instead of a list |
| `--overview` | One-pass overview: summary, top root entries, largest folders and largest files (`-t` sets the per-section count) |
| `--tree <PATH>`, `--depth <N>` (`--max-depth`), `--full` | Directory tree; `--full` ignores depth and the per-level limit |
| `-s, --search <PATTERN>` | Search by name |
| `-d, --duplicates` | Files with equal sizes |
| `--min-size <SIZE>` | Skip entries smaller than `500KB`, `100MB`, `1.5GB`, ... |
| `--exclude <PATTERN>` | Hide a path and everything below it (repeatable): glob such as `C:\Windows\*`, `re:<regex>`, a name such as `.git`, or a path prefix |
| `--exclude-meta` (`--hide-system`) | Hide NTFS metafiles in the volume root (`$MFT`, `$LogFile`, `$Recycle.Bin`, `System Volume Information`) |
| `--format <table\|json\|csv>`, `--json`, `--json-compact` | Output format (default `table`) |
| `-o, --output <FILE>` | Write to a file instead of the console |
| `--benchmark` | Timings, peak RAM and record counters on stderr |

### Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Not running as administrator |
| 2 | Volume or `--tree` path not found, not an NTFS volume, or invalid arguments |
| 3 | I/O error while reading the raw volume |

Only data is written to stdout; messages and errors go to stderr, so `mftree.exe C: --json | jq ...` is safe. See [AGENTS.md](AGENTS.md) for the full reference and the JSON shapes.

## Using it in scripts

```powershell
# PowerShell: warn about folders larger than 5 GB
$big = mftree.exe C: --dirs --min-size 5GB -t 50 --json | ConvertFrom-Json
$big | ForEach-Object { Write-Warning ("{0:N1} GB  {1}" -f ($_.size / 1GB), $_.path) }

# bash + jq: the 10 duplicate-size groups with the most wasted space, grouped by size
mftree.exe D: -d -t 10 --json-compact | jq 'group_by(.size) | map({size: .[0].size, count: length, paths: map(.path)})'

# CI: free the build cache when the disk is more than 90% full
$s = mftree.exe C: --summary --json-compact | ConvertFrom-Json
if ($s.used_bytes / $s.total_bytes -gt 0.9) { Remove-Item -Recurse -Force C:\build-cache }

# big files outside .git and NTFS metafiles, as CSV
mftree.exe D: --min-size 1GB --exclude .git --exclude-meta -t 100 --format csv -o big.csv
```

## Benchmark

Measured on the author's machine, one NVMe system volume (Windows 11) with ~3.5M MFT records and ~2.1M files:

| Tool | How it reads the disk | Time | Output |
|---|---|---|---|
| mftree | `$MFT` directly | **1.6 s** (median of 4 warm runs, 2.0 s cold; process start, scan and printing the top 10) | CLI, open source |
| WizTree 4.31 | `$MFT` directly | 4.56 s (scan, builds the full GUI tree) | GUI |
| dust 1.2.6 | recursive directory walk | 108 s (`dust -d 1 C:\`, elevated) | CLI, open source |
| PowerShell `Get-ChildItem -Recurse` | recursive directory walk | did not finish: aborts with `The system cannot find the file specified` inside `C:\Users`; walking all other top-level folders (468k of ~2.1M files) took 127 s | scripting |

These are single-machine, single-session numbers, and the tools do different amounts of work (WizTree builds a complete interactive tree; mftree prints a short list), so treat them as a rough comparison rather than a rigorous benchmark. `ncdu` has no native Windows build and was not measured.

## How it works

1. Opens `\\.\X:` with `FILE_FLAG_NO_BUFFERING`, reads the boot sector and MFT record 0, and decodes the data runs of `$MFT` (so a fragmented `$MFT` is supported).
2. A dedicated I/O thread streams `$MFT` in 4 MB aligned blocks through a bounded channel.
3. A rayon worker pool applies the update-sequence fixup and parses each record's attributes (`$FILE_NAME`, `$DATA`, `$ATTRIBUTE_LIST`).
4. Entries are stored in a flat vector indexed by record number with a shared UTF-16 names arena; full paths and folder sizes are computed on demand.

Corrupt records are skipped; parsing code never trusts on-disk lengths.

## Limitations

- Each file is shown once, under one name. Hard links are not expanded, so file counts and some folder sizes differ from tools that list every link (e.g. WizTree shows ~7% more files on a system volume).
- NTFS metafiles (`$MFT`, `System Volume Information`, ...) are included in the output.
- Sizes are logical file sizes, not size on disk.
- The volume is read live, so results can change slightly between runs.
- Not tested on 4Kn drives yet; the code reads 4096-byte units for the boot sector for that reason.
- There is no GUI or treemap view.
