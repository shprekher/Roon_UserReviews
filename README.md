# Roon File Reviews

**Your own album notes, right where Roon shows its reviews.**

Drop a `user_review.txt` into an album's folder and Roon offers it as **User review.** When Roon has no online review for the album, your local review is shown instead. If an online review is available, it stays the default, and you can choose **User review.** under *Read more*.

Edit the file, reopen the album, and the new text shows up.

Version **0.1.0** · Apache-2.0 · macOS only · experimental

Repository: [https://github.com/shprekher/Roon\_UserReviews](https://github.com/shprekher/Roon_UserReviews)

> **Read this first.** This is an unofficial experiment. Roon Labs didn't make it. It works by editing one of Roon's own program files. Current source supports **two exact Roon builds** (2.74, builds 1712 and 1716, on macOS), and a Roon update can break it without warning. The tagged **v0.1.0 release remains build-1712-only**.

> At the moment it's **source-only**: you compile it yourself, and there's no one-click installer. A packaged installer is planned but not built or tested yet. Take this on only if you're comfortable in a terminal, will make a backup first, and accept that it might not work on your machine. You can ask Codex, Claude Code or OpenCode to help follow these build instructions on a supported Mac.

> The review reader runs inside your Core and makes no network requests of its own. See [SECURITY.md](SECURITY.md) for the trusted-library assumptions and storage limitations.

## What it does

- Finds an album's folder from Roon's own track data, not by guessing from the title.

- Reads the file named exactly `user_review.txt` in that folder, or in a shared parent folder for multi-disc albums.

- Passes your text to Roon's review panel without rewriting it: Unicode, paragraphs, spacing and line breaks are preserved. Roon controls how the text is displayed. It accepts UTF-8 (with or without a BOM), up to **256 KiB**.

- Keeps online reviews first and adds yours as a separate, selectable source. If you deliberately pick your local review, that choice is respected.

- Leaves Roon behaving exactly as normal when the file is missing, blank, invalid, unreadable, or ambiguous (more than one candidate). It never falls back to some stale saved copy.

- Runs inside the Core, so there's no helper app, no watcher, no per-album setup, and no need to stay connected to another computer.

## What it leaves alone

- It does not write to Roon's database.

- It does not touch your music files, tags, or cover art.

- It does not create album overlays or open LevelDB.

- Roon keeps doing its normal database work in the background; this simply adds nothing to it.

The only thing you manage is a plain text file in your album folder.

## Architecture

Roon File Reviews reuses **Roon's existing album review interface**. It does not create a second interface or run a separate service. Instead, a version-checked patch embeds a small review-handling component (`RuntimeBridge`) inside Roon Server's `Roon.Broker.Core.dll`.

### How a review appears in Roon

```mermaid
flowchart TD
    A["Roon client requests an album review"] --> B["Roon Server's existing review pipeline"]
    B --> C["Patched method calls embedded RuntimeBridge"]
    C --> D["Find the album's local track folders using Roon library data"]
    D --> E["Read and validate user_review.txt candidates"]
    E --> F{"One unambiguous candidate with valid text?"}
    F -->|Yes| G["Wrap original callback and continue normal review request"]
    F -->|No| H["Continue normal Roon pipeline or callback unchanged"]
    G --> K{"Successful response with a container, or NotFound?"}
    K -->|Yes| L["Merge local review; online first unless local explicitly selected"]
    K -->|No| H
    L --> I["Roon's existing album review interface"]
    H --> I
    S["Roon client requests available review sources"] --> J["Second patched getter advertises User review. as a source"]
    J --> I
```

The bridge uses Roon's own album and track information to locate the right folder. When it finds a valid review, it adds the text to a successful normal review response, or shows it when Roon reports `NotFound`. Authentication errors, timeouts and other failures keep their original behavior. An online review remains the default unless you've selected your local review.

If no suitable local file is found, or an ordinary helper error occurs, the bridge preserves normal review handling. Multiple candidate files are treated as ambiguous even if only one contains valid text. The bridge only injects local text into album review requests.

Two existing methods in the broker assembly are modified: the method used during `GetLocalizedEntityText` requests and `get_SupportedMetadataContentSources`. The `RuntimeBridge` code is embedded into that assembly; no separately installed helper DLL or background service is needed at runtime.

### How installation works (current source-based workflow)

```mermaid
flowchart TD
    A["Stock Roon.Broker.Core.dll from supported build"] --> B["Verify exact original SHA-256"]
    B --> C["Build patched candidate using Mono.Cecil"]
    D["Locally built RuntimeBridge"] --> C
    C --> E["Verify candidate and generate patch report"]
    E --> F["Dry-run installation checks"]
    F --> G["User explicitly opts in to apply"]
    G --> H["Confirm local macOS target and Roon is stopped"]
    H --> I["Back up and verify original DLL"]
    I --> J["Atomically replace DLL with patched candidate"]
    J --> K["User starts Roon normally"]
```

The patcher selects an exact-build profile by the original DLL hash and refuses unknown or already-modified inputs. The installation script verifies the matching target and patch report, requires an explicit opt-in, and restores only the saved original for that build. It operates locally on the Core Mac; **network discovery or remote installation is not part of this source-based workflow**.

**Update compatibility:** the approach depends on private Roon methods, including compiler-generated implementation details. A small Roon update may change these even if album reviews look unchanged. Every new build requires separate inspection and testing; an old patched DLL must never be installed over a newer Roon version.

## Will it work on my setup?

Two Core builds have been tested on the maintainer's macOS installation. Build 1716 has partial live acceptance, described below.

| Component | Status |
| --- | --- |
| Roon Server | **2.74, builds 1712 and 1716**, exact hashes below; 1716 live acceptance is partial |
| Core operating system | **macOS 26.5.2, build 25F84** (the one install tested) |
| Clients | Native protocol checks passed; iPad and Android phone tested |
| Windows client → Mac Core | Expected to work, not tested |
| Windows / Linux Core, Roon OS / ROCK / Nucleus | **Not supported** |
| Build tools | .NET SDK **10.0.402**; Python **3.9+** (standard library only) |


The patcher accepts only these exact stock `Roon.Broker.Core.dll` hashes. Build 1712:

```
a61a72bc683db159a13fd08a14921f781cf7c2685a7c9ec193bcae075db2612d
```

Build 1716:

```text
22ec802699bddc942f4b53bd7e72103fb710af289c83c0760ba96c057913b94f
```

Build 1716 was installed and restarted successfully on 2026-11-04 using unchanged
runtime source: 50 offline bridge assertions passed, 46,907 unrelated method bodies
were preserved, and 13 native album checks passed for exact text and explicit source
selection. The native **User review.** label and existing online-review text and
attribution were verified. Full-library verification was stopped at the maintainer's
request after a stale historical album ID blocked the original batch; **a complete
build-1716 library pass and fresh GUI acceptance are not claimed**. No project
database writes occurred. The v0.1.0 tag/assets have not been replaced; use current
source for build 1716.

If your Roon is a different build, the patcher refuses to touch it. That refusal is deliberate as other builds are not tested.

## Installation (advanced)

This part is for people who are happy building from source on the machine that runs their Core. Nothing here ships a Roon file, a patched file, a database, music, or review text. You supply the Roon assemblies from your own lawfully installed copy.

Work directly on the **Core Mac**, on local storage. Don't patch an app sitting on a network (SMB) share.

1. Install the .NET 10.0.402 SDK and Python 3.9+.

2. Make an official Roon database backup, and keep a separate copy of the whole Roon application. **Quit Roon and its server completely**, and leave them stopped through the copy, build, and install steps. Note your Roon version.

3. Find the server's `MonoBundle` folder. In a combined Roon app it's usually `/Applications/Roon.app/Contents/RoonServer.app/Contents/MonoBundle`. A standalone server may lay things out differently, so check yours rather than guessing.

4. Copy the matching `MonoBundle` DLLs into the ignored `private/assemblies/` folder. Keep those private; never attach them to a bug report.

5. From this repository, build and test a local patch candidate. Dependency restoration needs internet access:

   ```sh
   dotnet restore bridge/Patcher/Patcher.csproj --locked-mode
   dotnet run --project bridge/Tests/Tests.csproj
   dotnet build bridge/Runtime/Runtime.csproj
   dotnet run --project bridge/Patcher/Patcher.csproj -- \
     private/assemblies/Roon.Broker.Core.dll \
     bridge/Runtime/bin/Debug/net10.0/RoonReviews.Runtime.dll \
     artifacts/Roon.Broker.Core.patched.dll
   dotnet run --project bridge/IntegrationTests/IntegrationTests.csproj -- \
     artifacts/Roon.Broker.Core.patched.dll private/assemblies
   ```

   It never overwrites an existing output. The report written next to the candidate records its hash and verifies that unrelated method bodies were left unchanged. Keep both files private. The candidate contains Roon's proprietary code.

6. Point `TARGET` at the exact installed broker DLL you found, and do a dry run first:

   ```sh
   TARGET='/Applications/Roon.app/Contents/RoonServer.app/Contents/MonoBundle/Roon.Broker.Core.dll'
   python3 scripts/assembly.py install --target "$TARGET" \
     --candidate artifacts/Roon.Broker.Core.patched.dll \
     --report artifacts/Roon.Broker.Core.patched.dll.json \
     --backup backups/first-install
   ```

   Look at the result, then repeat with `--apply --acknowledge-unsupported`. Before applying the patch, the tool checks that you're on local macOS, that Roon is stopped, that the file is the exact stock build, and that the backup and candidate are intact. It never starts or stops Roon itself and never edits the database. **This installer has passed synthetic tests, but it has not yet been run against a real Roon install.** If macOS blocks it on permissions or signing, stop and investigate. Don't disable Gatekeeper, strip quarantine, force-sign the app, or route around any protection.

7. Start Roon normally. Open a test album and check that the online review is still the default, that **User review.** appears as an option, and that picking it shows your text. If Roon won't start or playback breaks, quit it and follow the [rollback steps](docs/INSTALLATION.md).

## Everyday use

```
Music/
└── Example Artist — Example Album/
    ├── 01 - Example Track.flac
    ├── cover.jpg
    └── user_review.txt       ← your own UTF-8 review
```

For a multi-disc album, put **one** file in the shared album folder, not one in each disc folder. After editing, reopen the album or review screen. A new album works as soon as Roon has imported its tracks, with no command, scan, approval, restart, or database write needed.

Only use text you have the right to use. On purpose, this repository contains no album reviews, artwork, screenshots, or library exports.

## Good to know

- **It needs local tracks.** Streaming-only albums and mixed or ambiguous layouts may just keep Roon's normal behavior. Only the exact lowercase filename `user_review.txt` is recognized.

- **Roon updates can remove or break the patch.** Never put an old patched file over a newer Roon build. Stop and wait for a version that's been checked against it.

- This isn't a sandbox, a supported plug-in, or a promise against data loss.

## Credits and license

Original author and maintainer: Alexander Shprekher ([@shprekher](https://github.com/shprekher)).

Copyright 2026 Alexander Shprekher and Roon File Reviews contributors.

The original source is offered under the [Apache License 2.0](LICENSE). The IL patcher builds on [Mono.Cecil](https://github.com/jbevain/cecil) by Jb Evain, which stays MIT-licensed.
