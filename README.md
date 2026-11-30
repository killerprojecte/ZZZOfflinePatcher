# ZZZOfflinePatcher

**Pre-patch Zenless Zone Zero using the update data already downloaded by Collapse Launcher.**

ZZZOfflinePatcher is a Windows-oriented, local Sophon patch applier. It resolves the correct regional release metadata, reads Collapse's existing `ldiff` and chunk caches, reconstructs changed files, and updates the local installation without downloading game archives, chunks, or patch payloads.

> The default patch path intentionally follows Collapse's per-file update model. It does not build a second full-game staging tree, take whole-installation snapshots, or run a second full-manifest hash pass after patching. Chunk data is decompressed and checked while it is written; HDiff is handled by SharpHPatchZ.

## Features

- Global, mainland China, and Bilibili channel metadata selection.
- Automatic source/target version and component binding through the official regional index.
- Reuses Collapse's `ldiff`, `chunk_collapse`, and Sophon metadata cache.
- No game chunk, LDiff payload, or full game package downloads.
- HDIFF13 patching, CopyOver, Zstandard chunk reconstruction, and old-file chunk reuse.
- Bounded file-level concurrency and up to `min(8, logical CPU count)` chunk workers.
- Collapse-style sibling temporary files and immediate per-file replacement.
- Optional `stage` / `commit` / `rollback` mode for users who explicitly prefer the slower backup workflow.

## Requirements

- Windows 10/11 x64 for the prebuilt application.
- .NET 10 SDK to build from source.
- Network access is used only for official release/component indexes and missing manifest metadata. Game patch payloads must already exist in the local Collapse cache.

## Build

```powershell
./build.ps1 -Runtime win-x64 -SelfContained
```

The script builds the CLI, runs the test suite, and publishes a self-contained single-file executable to `artifacts/win-x64/`.

To build without a self-contained runtime:

```powershell
./build.ps1
```

## Usage

Close Zenless Zone Zero before patching. Collapse Launcher does not need to download anything again; make sure its preload has finished and the required local cache files are present.

```bat
ZZZOfflinePatcher.exe patch --game "D:\Games\ZenlessZoneZero_Global" --to 3.4.0 --region global
```

| Region | Argument |
| --- | --- |
| Global / international | `global` |
| Mainland China | `cn` |
| Bilibili channel | `bilibili` |

Optional cache locations can be added if Collapse stores data outside the default folders:

```bat
ZZZOfflinePatcher.exe patch --game "D:\Games\ZenlessZoneZero_Global" --to 3.4.0 --region global --cache "E:\ZZZCache" --metadata "E:\ZZZMetadata"
```

`--cache` and `--metadata` can be repeated. Normal usage does not require `inspect`, manual manifest IDs, or deleting cache files.

## Commands

- `patch`: create a plan and apply the update immediately (default path).
- `plan`: create a plan without changing game files.
- `inspect`: inspect local manifests and cache files.
- `verify`: explicitly hash every file in a saved target manifest.
- `stage` / `commit` / `rollback`: optional full staging and backup workflow.
- `status`: show the state of a staged transaction.

For a fully offline metadata lookup, use a previously saved official index:

```bat
ZZZOfflinePatcher.exe patch --game "D:\Games\ZZZ" --to 3.4.0 --region global --offline
```

If the official index or required manifest is not already cached, `--offline` stops instead of making a network request. Without `--offline`, only official metadata may be fetched; game payload downloads remain disabled.

## Patch execution model

The normal `patch` command follows the same broad execution stages as Collapse:

1. Resolve the official regional branch and matching component manifests.
2. Identify target files and the local patch/chunk route.
3. For HDiff assets, check whether the target file is already current and validate the old source file before applying the patch.
4. Apply HDIFF13 with the upstream buffer/SIMD policy, or reconstruct chunks with bounded parallel workers.
5. Validate each reconstructed chunk while writing it. Chunk cache contents are not pre-decompressed during planning.
6. Replace each completed target file, remove obsolete files listed by the selected patch metadata, and write `game_version` last.

The patcher does not pre-hash entire patch containers or decompress/hash every cached chunk twice. `verify` remains available when a user explicitly wants a complete target-manifest audit.

## Recovery and safety

The default path writes each changed file to a sibling temporary file and replaces that target after the file operation succeeds. If the process is interrupted, rerun the same `patch` command; already-correct target files are skipped during planning. As with Collapse's normal update path, the default mode does not retain a full old-version backup and does not promise whole-installation rollback.

For users who need a full backup and rollback, use the optional `stage` workflow. It consumes additional disk space and performs extra transaction checks by design; it is not the default path.

Do not run the game while patching. Do not manually delete Collapse's cache files. If required local payload data is missing, the tool reports the missing input and stops; it never downloads game payloads or marks the version updated when required files could not be reconstructed.

## Supported formats and limitations

- Sophon protobuf manifests and supported JSON exports.
- Zstandard-compressed manifest metadata.
- HDIFF13 patch payloads, including bounded slices inside an LDiff container.
- Raw CopyOver and Zstandard/raw chunk caches.
- MD5 and XXH64 chunk verification.

Unsupported HDiff variants are rejected rather than silently treated as raw files. Pre-patching changes local files only; it does not bypass server maintenance or make the game playable before the official service opens.

## Architecture

```text
src/
  ZZZOfflinePatcher.Cli/       Command-line interface
  ZZZOfflinePatcher.Core/
    Discovery/                 Installation and region detection
    MetadataIndex/             Official regional release/component binding
    Manifests/                 Sophon protobuf/JSON parsing
    Planning/                  Local cache and reconstruction planning
    Execution/                 HDiff, Zstandard, and chunk reconstruction
    Transactions/              Collapse-style direct patch and optional staged mode
vendor/sophon-format/          Sophon protobuf schema references
tests/                         Offline regression and fixture tests
```

## Third-party components

The project uses SharpHPatchZ, ZstdSharp.Port, and System.IO.Hashing. The Sophon protocol schema is based on the MIT-licensed Collapse Launcher Sophon implementation. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and bundled license files for details.

## Disclaimer

ZZZOfflinePatcher is an independent community tool and is not affiliated with HoYoverse, miHoYo, or Collapse Launcher. Use it at your own risk and keep your original game data safe.
