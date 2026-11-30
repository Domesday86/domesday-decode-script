# Plan: from captures to a VP415e disc pack

Status: **phases 0–7 are built, and `selection.yaml` is decided.** The
Volcanoes pack passed its hand check on the player on 2026-10-29, the last of
phase 7's exit criteria. Phase 8 is under way: Domesday Community South and
National A and the two EcoDisc and two Countryside sides are complete, each
checked on the player, and National B and City Culture 1 and 2 are built. Since 2026-11-01 that check
is no longer part of the build: the repo covers only the automation, and `install-pack.sh` is how a
pack gets to the player.
Volcanoes is the pilot disc; the other discs follow once the process is
proven on it.

## Goal

Run one repeatable, scripted process that takes the raw RF captures of a disc
and produces what the [VP415e](https://github.com/Domesday86/vp415e) emulator
loads for one disc side:

| File | What it is |
| --- | --- |
| `<stem>.mkv` | Stacked, dropout-corrected video and audio, with decode-orc's disc metadata embedded |
| `<stem>.dat` | The stacked, verified VFS (ADFS) data image recovered from the EFM track |
| `<stem>.dat.bsm` | Bad sector map for the `.dat`: one sector index per line for anything not recovered (empty when the image is complete) |

There is **one emulation output per AIV title**: one Volcanoes pack, and one
stem for each side of a multi-side title such as Domesday. All of a title's
usable disc sets go into that single output. A set that turns out to be an
outlier (a different pressing, a soft or badly damaged capture) is
**dropped**. It never becomes a second, alternative output.

For Volcanoes the stem is `volcanoes_stack`, the name vp415e already uses.
vp415e has no manifest or config file (one was removed in its decision 0048).
A side is just these three files sharing a stem in the media directory. The
"pack" is those three files plus a provenance record kept beside them.

The process must be **incremental**. A re-run with nothing changed does no
work. A re-run after a change (a new capture, a newer pinned tool, a changed
parameter) redoes only the stages downstream of that change.

## The pipeline

```
.ldf captures ─(1) ld-decode rev8─▶ .cvbs + .meta + .efm (+ audio)     one per set
                                         │
                (2) per-set decode-orc project   (orc-cli, one per set)
                    ├─ EFM sink ─▶ <set>_efm.dat + .dat.bsm + .dat.txt
                    └─ SNR / dropout / burst analysis ─▶ JSON + CSV
                                         │
                (3) stack project: tools refresh --dry-run
                    Disc Mapper on every set, then Source Alignment
                    ─▶ frame maps, offsets, pressing groups, soft sources
                                         │
                (4) selection: pressing / outlier decision ─▶ selection.yaml
                                         │
            ┌────────────────────────────┴───────────────────────────┐
  (5) stack project (chosen sets)                    (6) vfs-stacker + vfs-verifier
      Disc Mapper → Source Align → Stacker               chosen sets' .dat/.bsm
      (Weighted) → Dropout Correct → Video Sink          ─▶ volcanoes_stack.dat/.bsm
      ─▶ volcanoes_stack.mkv
            └────────────────────────────┬───────────────────────────┘
                (7) pack assembly and acceptance checks
```

## The tools, as pinned

The facts below come from the current sources: decode-orc `main` at
`31d22e64` (2026-10-23), vfs-verifier `41ab10c`, vp415e `8dfcd3e`.
decode-orc and vfs-verifier are pinned as flake inputs alongside ld-decode.
vp415e is read only as the definition of what a side must look like.

### ld-decode rev8

It writes `<stem>.cvbs` plus a `<stem>.meta` SQLite sidecar, and with EFM on,
`<stem>.efm` and `<stem>.efm.meta`. The Volcanoes script already decodes with
EFM on. decode-orc's CVBS source finds the audio, EFM and AC3 sidecars beside
the capture by stem, so a CVBS source takes only `input_path`. Its sample
encoding must stay at **From metadata**. It accepts the signal states
`STANDARD_STABLE_LOCKED` and `STANDARD_STABLE_UNLOCKED` and refuses any other.

### decode-orc (`orc-cli`)

Everything this pipeline needs runs headlessly
(docs/cli-user-guide/overview.md and multi-disc-stacking.md):

- **Editing a project:**
  - `nodes list|get|set|reset` address stages by name ("Disc 1", "Disc 1
    map", "Align", "Video Out").
  - `nodes set` validates every value and can write to a new file with
    `--output`.
  - `nodes list --json` reports each CVBS source's `signal_state` and
    `sequence_continuous`, so captures can be checked before anything runs.
- **Disc Mapper:**
  - `tools run <prj> field_mapping --node "Disc N map" [--apply]` builds a
    Frame Map's `ranges` from CAV picture numbers or CLV timecodes, with
    `PAD_n` entries for player skips.
  - It drops split-field frames (a skip mid-frame), and among duplicate
    pictures it keeps the best copy, scored on burst, SNR and dropout share.
  - It exits `6` if a disc cannot be mapped.
- **Source Alignment:**
  - `tools run <prj> source_alignment --node Align [--apply]` places each
    source by its median (picture number − position) and writes
    `alignmentMap` and `alignmentMode`.
  - `pad_for_alignment` now also pads every output at the tail to the longest
    one.
  - Its report adds a **capture comparison**: each source's noise, the
    **pressing groups** (when there are 4 or more sources), and a warning for
    any source that is **soft** at 5–6 MHz (below 0.75 of typical).
- **Refresh:**
  - `tools refresh-config <prj> <node> <tool>` records which tool refreshes
    each stage.
  - `tools refresh <prj> [--dry-run] [--json] [--process]` maps every disc,
    aligns them, saves only if every tool succeeded, then optionally runs the
    project.
  - **A refresh always reruns its tools, even on unchanged captures.**
    Skipping work is this repo's job (phase 0).
- **Analysis sinks:**
  - `tools run <prj> snr_analysis|dropout_analysis|burst_level_analysis
    --node … --json [--csv f]` gives per-source summary statistics and
    per-frame figures, without `--process`.
- **Processing:**
  - `orc-cli <prj> --process` runs **every** sink in the project, so each
    pipeline stage gets its own project.
  - Any `*_path` parameter is resolved against the project file's directory.
  - Sinks do not create their output directories.
- **Exit codes:**

  | Code | Meaning |
  | --- | --- |
  | 0 | ok |
  | 1 | error |
  | 2 | not found or unknown key |
  | 5 | project or capture refused |
  | 6 | analysis failed |
  | 130 | cancelled |

  A script can branch on all of them.

The stages have changed in ways that matter here:

- **Stacker `mode: Weighted`** is the new default and the recommended mode.
  - It measures each source's noise for every 500 frames, and works out the
    pressing groups from the pairwise differences (with 4 or more sources).
  - It weights the sources so that each pressing counts about once, and a
    cleaner disc counts more within its pressing.
  - It marks samples the sources disagree on as low-confidence dropout
    (severity 25), which Dropout Correct then repairs.
  - Each field is checked against the median of all inputs, and an input that
    carries a different picture there is left out of that field.
  - `Auto` and `Smart Mean` are deprecated and `smart_threshold` is gone. The
    hand-built `Volcanoes.orcprj` (`mode: Auto`) now loads as `Weighted`, so
    its output can no longer be reproduced exactly.
- **Stacker `efm_stacking`:** keep it at `Disabled`. On the National A tests
  every combining mode recovered fewer sectors than the best single source.
  EFM is therefore not stacked in decode-orc at all here; it is stacked at
  the sector level by vfs-stacker.
- **Video sink:**
  - `mkv-ffv1-bt601` ("FFV1 for VP415e") is the player format: lossless FFV1
    on the BT.601 720-wide grid, 16 slices, 24-bit FLAC at 48 kHz.
  - `embed_disc_metadata` adds the `orc-disc-metadata.yaml` attachment.
  - `luma_nr`/`chroma_nr` have been replaced by `noise_reduction` (dB, default
    0). It stays 0 for an emulator pack, so the pack is the stacked signal
    with nothing added.
  - The `display_aspect_ratio` default moved from `auto` to `4:3`. Packs
    were 4:3 until decode-orc 6e8e467 (2026-11-12): `4:3` puts the whole
    720-wide frame, blanking margins and all, into 4:3, which leaves the
    picture about 2.5% too narrow. **Packs now take `auto`**, as decode-orc's
    LaserDisc Emulation Formats require: the BT.601 sample aspect ratio,
    128:117 on 625-line and 1936:2133 on 525-line, which displays the
    analogue active line (702 or 711 samples) at 4:3, so a circle is a
    circle. The projects set it explicitly rather than relying on the
    default.
  - `mkv-h264` ("H.264 for VP415e", since decode-orc 6e8e467) is the lossy
    companion: the same grid, aspect, frames and disc metadata, in H.264
    High 4:2:2 Intra, every frame a keyframe (all-intra since decode-orc
    07f284b; High 4:2:0 with a one-second closed GOP before), and AAC
    audio. Every pack carries it as `<stem>-lossy.mkv`, from a second
    video sink, Video Out Lossy.
  - **Chroma decoder:** chosen per side, by content.
    - `palstill` (since 7995d1f; `transform2d` before) for still frames.
    - `transform3d` for motion.

    A 3D decoder separates chroma using the frames on either side. On a disc
    of stills those neighbours are unrelated pictures, so it gains nothing
    there and risks bleeding between pictures. `pal2d` is not used.

I probed the hand-built `vp415e_projects/Volcanoes_output/volcanoes_stack.mkv`
(made with `auto` aspect and `transform3d`). It is FFV1 720×576, `yuv422p`
8-bit, 25/1 fps, with every packet a keyframe, 48 kHz 24-bit stereo FLAC, and
the metadata attachment. That is exactly what vp415e accepts, so no re-encode
is needed. Phase 5 also checks the sample aspect ratio (now 128:117) and that the
coded size is still 720×576.

### vfs-stacker and vfs-verifier

- **vfs-stacker:** `vfs-stacker -o out.dat a.dat b.dat …`
  - It merges sector by sector, voting among the sources that do not list the
    sector in their `.bsm`, and writes `out.dat.bsm`.
  - On a split vote the first input wins, so inputs go in best-first order.
  - It checks pairwise alignment first, and aborts on wide disagreement unless
    given `--force`.
  - It groups conflicts by which sources dissent, and reports a recurring
    dissent pattern as **systematic: a version (pressing) difference**.
  - It ends with `RESULT: GOOD | INCOMPLETE | UNKNOWN`, but **exits 0 for all
    three**, so the result line has to be parsed.
- **vfs-verifier:** `vfs-verifier image.dat` (reads `image.dat.bsm`)
  - It checks the ADFS structure: the free space map checksums, the root
    directory, the image length against the map, object sectors against the
    `.bsm`, and fill-only sectors the `.bsm` does not account for.
  - It exits 0 whenever it completes, so the verdict comes from parsing its
    log.
  - It holds **no reference hashes**, does not descend below the root
    directory, and cannot check file contents (ADFS has no per-file
    checksum).

No tool compares the image with a known-good one, so the pipeline has to
define **bit-perfect** for itself. An image counts as bit-perfect when:

1. vfs-stacker reports `GOOD`: no sector in file data, the filesystem's
   metadata or allocated space is still bad;
2. vfs-verifier passes: the filesystem is located and whole, no object holds
   a bad sector, and no bad sector lies in allocated space that no object
   lists;
3. no sector the filesystem depends on was taken from a single capture, and
   no sector at all was decided by a majority, a split vote or a contested
   consensus.

The `.bsm` is not empty, and cannot be. Most of an AIV disc's EFM track is
free space that no capture recovers (86% of Volcanoes), so the test is about
what the filesystem needs, not every sector (phase 6, as built).

Once an image passes, its SHA-256 is recorded in the repo as the reference
for later runs.

### vp415e

At load time vp415e refuses a side unless:

- the mkv is Matroska/FFV1, with every packet a keyframe;
- the video is 720×576 `yuv422p` 8-bit at exactly 25/1;
- the audio is 48 kHz (otherwise the side plays silently);
- the metadata attachment's `video.frame_count` equals the container's frame
  count;
- any `.bsm` that is present parses.

For the disc metadata, vp415e follows decode-orc's
[Embedded Disc Metadata Format](https://decode-orc.github.io/decode-orc/technical/disc-metadata-format/)
(`docs/technical/disc-metadata-format.md`, `format_version` 1.0). That spec,
not vp415e's code, is the contract the pack is checked against. The parts
that matter here:

- **Finding the document.** It is an attachment named
  `orc-disc-metadata.yaml`, MIME type
  `application/vnd.decode-orc.disc-metadata+yaml`, in Matroska only.
- **Reader contract:**
  - `format` must be `orc-disc-metadata`;
  - `format_version` is a quoted `MAJOR.MINOR`, where an unknown MAJOR is
    refused and an unknown MINOR is read;
  - the `ORC_*` container tags mirror the summary, and
    `ORC_DISC_METADATA_VERSION` matches `format_version`.
- **Address map:**
  - `kind` is `cav_picture` or `clv_timecode`;
  - `runs` follow `address = address₀ + (f − file_frame) −
    |unnumbered ∩ [file_frame, f)|`;
  - the sets `unnumbered` (never numbered: no address), `undecoded` (numbered
    but not recovered) and `unmapped` (no run, typically lead-in) each come
    as `ranges` or `bitmap`;
  - **every address the file states resolves to exactly one file frame**, and
    nothing is interpolated.
- **File frames** are 0-based and contiguous. `source.first_frame` is
  provenance only.
- **Disc values** (`disc.*`) are voted across fields, with
  `confidence.agreement`. A value never recovered is omitted, not guessed.
- **Events:** `lead_in`, `lead_out`, `stop_codes`, and `chapters` (which
  lists transitions only).
- **Known limitation:** PAL picture numbers at or above 79 999 decode
  incorrectly. No Domesday or AIV side goes that high (Volcanoes ends at
  54000), but the check asserts it.

The `.dat` is optional for the player, but required for a complete pack. On
the player, the media must be owned by group `vp415d`, with directories
`2775` (setgid) and files `0644`.

## Phases

### Phase 0: Tooling and the incremental framework

**Flake.** Two inputs join `ld-decode`:

```nix
decode-orc.url   = "github:simoninns/decode-orc";
vfs-verifier.url = "github:Domesday86/vfs-verifier";
```

vp415e is not an input. No build step runs it, because it cannot run without
the player's hardware. Its acceptance rules are re-implemented as the phase 5
checks instead.

- The dev shell gains `orc-cli`, `vfs-stacker` and `vfs-verifier`, plus
  `sqlite` and `yq` for reading `.meta` files and the metadata YAML.
  `orc-cli` is decode-orc's `apps.orc-cli` / `${decode-orc}/bin/orc-cli`.
- `flake.lock` is the single record of every tool revision. Outputs are filed
  under the revision that made them, as decodes are now
  (`ld-decode-16dc70f`): `orc-<rev>` and `vfs-<rev>`.
- `nix eval` checks that the tool on `PATH` is the locked one, in the same
  way `decode-*.sh` already checks ld-decode.

**Shares.** Every stage reads from or writes to two network shares: the
capture library and the decodes area.

The library is **read-only and is never written to**. Every output of every
stage goes to the decodes share. That includes intermediate files, temporary
names, stamps, logs, reports and generated projects. Nothing is ever written
next to a capture, and nothing goes to local disk or `/tmp`: scratch space is
`$DD_DECODES/decode-script/.work/`. The only things that land in the repo
are the reviewed decisions committed by hand (frame maps, `selection.yaml`,
reference hashes). `lib/stage.sh` enforces this: before writing, it resolves
every output path and refuses any path that does not lie under the decodes
mount, including one that resolves into the library. A share that has silently not mounted
is worse than a missing tool. On macOS an unmounted `/Volumes/<share>` can
still exist as an ordinary empty directory, and a decode written there fills
the local disk while looking like progress. A stale mount can also make every
stamp look missing, and so trigger a full rebuild. So shares are checked
first, by every script, and mounted when they can be.

- **Configuration.** `shares.conf` (committed) names each share by role, with
  its expected mount point and how to mount it on each platform:

  | Role | Mount point (env override) | macOS (this host) | Linux (decode host) |
  | --- | --- | --- | --- |
  | `library` | `DD_LIBRARY`, default `/Volumes/Domesday86_Library` | SMB `//sdi@raid._smb._tcp.local/Domesday86_Library` | NFS `10.0.1.4:/volume1/Domesday86_Library` |
  | `decodes` | `DD_DECODES`, default `/Volumes/Domesday86_Decodes` | SMB `//sdi@raid._smb._tcp.local/Domesday86_Decodes` | NFS `10.0.1.4:/volume1/Domesday86_Decodes` |

  A git-ignored `shares.local.conf` overrides it for each host: another
  server, user, transport or mount point. No password is ever stored in the
  repo. SMB credentials come from the macOS Keychain, and NFS needs none.
  `DD_OUTPUT` keeps its meaning and defaults to `$DD_DECODES/decode-script/<disc>`.
- **Check** (`lib/shares.sh`, `ensure_shares <role>…`). A share passes only
  if all of the following hold:
  1. **It is a mount.** The path is the root of a mount, not a directory on
     the parent filesystem. On Linux that is `mountpoint -q`. On macOS,
     `stat -f %d` must differ from the parent's, confirmed by `mount`.
  2. **It is the right mount.** The source and filesystem type match the
     config (`smbfs` or `nfs`, server, share or export). This catches the
     macOS habit of mounting a second copy at `/Volumes/Domesday86_Library-1`
     when the expected path is taken. In that case the script reports where
     the share actually is, rather than using an empty directory.
  3. **It responds.** `stat` and `ls` on the root must finish within a
     timeout, run in a background subshell, so that a hung NFS mount fails in
     seconds instead of blocking the script.
  4. **It has the right content.** For the library, one capture from
     `sources.sha256` must be present with the right size (a size check, not a
     hash, so it stays instant). For decodes, a `.domesday86-decodes` marker
     file at the share root must exist.
  5. **It has the right access.**
     - The library must be readable. Nothing tests whether it is writable:
       a write test is itself a write. Where the platform reports mount
       flags, a library mounted read-write gets a warning, since the share is
       meant to be read-only on the server too.
     - Decodes must be writable. This is tested by creating and removing a
       file under `decode-script/.work/`.
- **Mount** (`mount-shares.sh`, also called by `ensure_shares` when a check
  fails because the share is absent):
  - **macOS SMB:** `osascript -e 'mount volume "smb://sdi@raid._smb._tcp.local/Domesday86_Library"'`.
    It uses the Keychain credentials, mounts under `/Volumes/<share>` and
    returns only once the mount is up. If a stale empty directory blocks the
    path, the script stops and says so; it does not mount at a `-1` path.
  - **Linux NFS:** the host's own mount setup is left as it is, and the repo
    ships no fstab or automount snippet. The script runs `mount <mount
    point>`, which works when the host already defines the mount. Otherwise
    it stops and prints the `sudo mount -t nfs -o ro …` (library) or
    `sudo mount -t nfs …` (decodes) command to run. It never calls `sudo`
    itself.
  - After mounting, the full check runs again. A share that mounts but then
    fails the content or access check is an error, never a retry loop.
- **Use.** `decode-*.sh`, `verify-sources.sh` and `build-pack.sh` call
  `ensure_shares` before any other work. `build-pack.sh` also re-checks the
  shares before each stage, because they can drop during a run lasting
  several hours. A stage that fails partway leaves no stamp (see below), so
  re-running after a remount resumes where the run stopped. `build-pack.sh
  status` reports the share state first. `--no-mount` checks without
  mounting.
- **Paths that survive mount points.** Generated decode-orc projects live on
  the decodes share and use paths relative to the project file. A project
  opened on this Mac (`/Volumes/…`) and on the Linux host (`/home/sdi/raid/…`)
  therefore resolves the same files. The hand-built projects use absolute
  Linux paths, and could not do this.

**Stamps.** A small shell library, `lib/stage.sh`, implements stamp-and-skip
for every stage:

1. **Key.** A stage's stamp key is a hash of its declared inputs:
   - the stamps of its upstream stages;
   - the `sources.sha256` lines of the captures it reads;
   - the locked rev of each tool it calls;
   - its parameters, including the generated project file, normalised so
     that only content counts.
2. **Skip.** If the key matches the `<output>.stamp` beside the outputs and
   the outputs exist, the stage prints `up to date` and does nothing.
3. **Run.** Otherwise it runs into temporary names. On success it moves them
   into place and writes the stamp last, so an interrupted run never looks
   complete.

**Two versions kept.** Each rev-named output (`ld-decode-<rev>`,
`orc-<rev>`, `vfs-<rev>`, and the pack) keeps **the current version and the
one before it**, and no more. This covers the intermediate stages too:
`set`, `map`, `compare`, `video` and `quality` all write into `orc-<rev>`.
The current version is the one the run uses (for the pack, the one `pack`
links to), and the previous one is the newest complete version before it.
Every other version is deleted, complete or not, so a failed or interrupted
attempt is cleared out as well. Pruning happens when a stage stamps a new
version, and again over every output at the end of each `build-pack.sh` run
that succeeds, even one that built nothing. A failed run never removes
anything: its attempt stays for a person to look at until the next run that
succeeds. `status` lists the versions held for each stage.

Stamps chain, so no stage rehashes a multi-gigabyte output: a downstream stage
sees a new key because an upstream stamp changed. `--force <stage>` reruns a
stage regardless. `status` lists each stage as up to date or stale, with the
reason, and runs nothing. The `tools refresh` caveat above is handled the
same way: the stamp gates the refresh, so unchanged captures are never
re-mapped.

**Driver.** `build-pack.sh <disc> [status] [--from S] [--until S] [--force S]`
reads the same set table as `decode-<disc>.sh` and `verify-sources.sh`, so
there is still one list of captures. Per-disc settings live in
`discs/<disc>/`: the stem, the template project, and any overrides.

**Project files.** The disc sets rarely change, so the scripts are not
dynamic. Each disc side gets **committed project files written for its own
selected sets**: `discs/volcanoes/stack.orcprj`, and the per-set projects
for phase 2. They are built once (in the GUI or by hand), with:

- stages named "Disc 1"…"Disc N", "Disc N map", "Align", "Stack", "DOC" and
  "Video Out";
- refresh tools recorded with `tools refresh-config`: `field_mapping` on
  every map, `source_alignment` on Align.

Each run copies the project to the decodes share and points its sources at
the current decodes with `orc-cli nodes set`. Nothing else in the project
changes. Adding or dropping a set means editing the committed project, which
is a rare and deliberate change that shows in review.

**Exit criteria:**
- `nix develop` provides every tool at its locked rev.
- `mount-shares.sh` brings up both shares from an unmounted state on macOS,
  and on Linux when the host defines the mounts.
- `ensure_shares` refuses each of these:
  - an empty stand-in directory;
  - a `-1` mount;
  - an unresponsive mount;
  - a read-only decodes share.
- `build-pack.sh volcanoes status` on an empty tree lists every stage as stale.

**As built.** All the exit criteria are met.
- `tests/shares-test.sh` (macOS) checks each refusal against a real
  read-only mount made from a scratch disk image.
- `tests/stage-test.sh` checks the write guard, the stamps and pruning.

Where the build settles something the text above left open:

- **Layout** under `decode-script/volcanoes/`:

  | Stage | Directory |
  | --- | --- |
  | `decode:<DS>` | `<DS>/ld-decode-<rev>/` |
  | `set:<DS>` | `orc-<rev>/sets/<DS>/` |
  | `map` | `orc-<rev>/map/` |
  | `video` | `orc-<rev>/video/` |
  | `vfs` | `vfs-<rev>/` |
  | `pack` | `pack-<key>/` |

  Each directory holds a `stage.stamp`. An `orc-<rev>` version counts as
  complete once `video/stage.stamp` exists; the other directories are
  complete once their own stamp exists.

  Each version's name also ends in a date, `-YYYYMMDD-HHMMSS`, for whoever
  reads the listing (`orc-2611e5b-20261027-101500`). It is the time the run
  that first made the version started, taken once per run, so every version
  one run makes carries the same date; the decode script that `build-pack.sh`
  runs inherits it. A version a later run reuses keeps its date, because the
  version is found by its revision or key, never by its date. Versions named
  before dates were added are found and reused as they are.
- **`select`** has no stamp of its own. It is decided once
  `discs/<disc>/selection.yaml` exists. `video`, `vfs` and `pack` take that
  file's content as an input, and read their sets from `.video.sets[]` and
  `.vfs.sets[]`. Phase 4 can add to that format, but should keep those two
  lists.
- **Project files** are expected at `discs/<disc>/stack.orcprj`, at
  `discs/<disc>/set-efm.orcprj` and `set-quality.orcprj`, which every set
  shares (since phase 2), and at `discs/<disc>/map.orcprj` (since phase 3).
  Until `stack.orcprj` is written, the `video` stamp records it as missing.
- **Linux mount points** default to `/home/sdi/raid/{library,decodes}` in
  `shares.conf`, matching the host's NixOS automounts. A host that differs sets them in `shares.local.conf`.
- **Scratch.** Once the decodes share passes its check, `ensure_shares`
  points `TMPDIR` at `decode-script/.work/`. That catches every `mktemp` in
  the decode scripts and in `find-disc-start.sh` without changing them.
- **macOS uses NFS, not SMB.** The table above has changed for the Mac,
  which now mounts the same NFS exports as the Linux host. Its own mount
  points are under `/Users/Shared/Domesday86/`, and the SMB mounts in
  `/Volumes` are ignored. An ordinary user cannot make an NFS mount on macOS,
  so the osascript route is gone. Instead `sudo ./mac-nfs-mount.sh` mounts
  the shares once after each boot. It mounts the library and the SFTP share
  read-only (`resvport`, `nfc`), so the never-written rule holds at the mount.
  A script that finds a share missing names that command rather than calling
  sudo.
- **The share tests on NFS.** `tests/shares-test.sh` keeps its disk image on
  the decodes share. Its mount point is an empty directory in `/tmp`, because
  macOS attaches an image only at a directory the user owns, and on NFS
  every directory belongs to the server's user.

### Phase 1: Decode every set with ld-decode rev8

`decode-volcanoes.sh` already decodes all five sets. It uses
`--V4300D_coherent_subtract`, keeps EFM on and resolves each start, and writes
to `decode-script/volcanoes/<DS>/ld-decode-16dc70f/`. It changes as follows:

- **Skip an up-to-date decode instead of dying.** A decode whose stamp matches
  is skipped. The stamp covers:
  - the capture fingerprint;
  - the ld-decode rev;
  - start, length and flags.

  A decode with no stamp, or a different one, is reported as stale and is never
  silently overwritten. Replacing it still takes `--force`. Today's five
  decodes can be given stamps after the fact, once checked, so they are not
  redone.
- **Verify first.** `verify-sources.sh Volcanoes` runs before any decode, so a
  changed or missing capture is caught before hours of decoding.
- **Check every result:**
  - `.cvbs`, `.meta`, `.efm` and `.efm.meta` are all present.
  - `orc-cli nodes list --json` reports an accepted `signal_state` for the
    source.
  - The frame count is about 54,000 plus the lead-in.
  - `.efm` is non-empty over the span where EFM is known to be (on DS4 and
    DS5, from about picture 47000 to the end of the side).
  - Record whether rev8 carries analogue audio inside `.cvbs`/`.meta` or in
    separate sidecars.
- Concurrency stays at the measured best of `-t 4 -j 2` (docs/performance.md).

**Exit criteria:** five decodes, and a re-run that does nothing and finishes in
seconds.

**As built.** Both exit criteria are met.
- **The five full decodes** were made on 2026-10-23 on this Mac, an M4, by
  `build-pack.sh volcanoes --until decode`. Two ran at a time with four
  workers each, at 12.5–13 FPS each (18.6 FPS for DS5, which ran alone). The
  whole run took 3 h 5 min.
- **Every set passed its checks:**
  - 54,003–54,005 frames;
  - `STANDARD_STABLE_UNLOCKED`, which decode-orc accepts;
  - EFM t-values on all of the roughly 7,000 frames from picture #47000.
- **Sizes:** each set is 76.6 GB of CVBS, 2.0 GB of EFM and 622 MB of WAV.
  The five come to 369 GB.
- **A re-run** finds all five up to date and finishes in about 5 s, most of it
  entering the dev shell.
- **VBI picture numbers.** The ld-decode log shows 25–45 frames per set whose
  picture does not follow the one before it. They are single-frame VBI
  misreads (DS3 reads #49821 as #69486) and small skips and repeats. The
  Disc Mapper deals with these in phase 3. `check.txt` counts them, and
  reports the first and last frames' pictures rather than the smallest and
  largest.

Where the build settles something the text above left open:

- **Shared description.** `lib/decode.sh` describes a decode stage for both
  `decode-volcanoes.sh`, which builds and stamps it, and `build-pack.sh`, which
  asks whether it is up to date. The flags come from one `DECODE_FLAGS=(…)`
  line in the decode script, which `build-pack.sh` reads as it reads `SETS`.
  The stamp's inputs are the source line, the ld-decode rev, `start`, `frames`
  and `flags`. Threads and jobs are left out, since they change only the
  speed.
- **The start.**
  - The stamp records the start ld-decode was given.
  - `build-pack.sh` reads that start from the `.start` cache beside the
    decode. The cache line now ends in `target=<first picture>` and is used
    only for the same lead-in and picture.
  - A cache from before this change is re-resolved once.
- **The decode stage in `build-pack.sh`.** It runs the decode script on the
  stale sets, using `discs/<disc>/disc.conf`'s `DECODE_JOBS=2` and
  `DECODE_THREADS=4`. A forced set (`--force decode:DS3`) is passed on with
  `--force`.
- **Unstamped outputs.** `stage_state` now reports outputs that have no stamp
  as `stale: not stamped (…)` rather than `never built`. The decode script
  refuses such a decode without `--force`, or checks and stamps it with
  `--adopt`. There were no decodes under `decode-script/volcanoes/` to adopt:
  the hand-built project's decodes are `ld-decode-2454ee6`, on a Linux path.
- **The checks** are written to `check.txt`, which is a stage output:
  - **Frame count.** A whole side must be 54,000 pictures plus the lead-in
    kept, within 1%. A `--frames N` decode may come out up to
    `(opens − start) + 1` short, because `--length` counts from the start
    ld-decode is given, not from where its writer opens.
  - **decode-orc's view** comes from a one-source template project in
    `.work`, pointed at the decode with `orc-cli nodes set` and listed with
    `nodes list --json`.
  - **Picture numbers** are taken from ld-decode's log, which names the CAV
    picture on every frame it writes.
- **EFM.**
  - The front end writes t-values on every frame, including the ones before
    picture #47000 that have no EFM data. A t-value check therefore proves
    little.
  - The share of t-values in T3–T11 doesn't separate them cleanly either: about
    63% before the data against 83% within it, on DS4.
  - So phase 1 checks only that the span has t-values, as written. Phase 2's
    EFM sink is the real test.
- **Audio.** rev8 writes analogue audio as a sidecar beside the decode,
  `<stem>_audio_0.wav` ("Analogue stereo" in `.meta`), and also writes
  `<stem>.dropouts.meta`. Neither is a stamped output. `check.txt` records the
  audio sidecar.

### Phase 2: Per-set EFM and quality

Each set gets a small generated project in `volcanoes/orc-<rev>/sets/<DS>/`. It
has a CVBS source with two consumers:

- an **EFM Sink** (`decode_mode: data`, `output_metadata`, `report`) writing
  `<ds>_efm.dat`, `.dat.bsm` and `.dat.txt`;
- the **SNR**, **Dropout** and **Burst Level** analysis sinks.

The EFM sink is run with `--process`. The analysis sinks are run with
`tools run … --json --csv`, which writes their statistics without having to
process the project again. The EFM sink reads the raw source and does not
depend on the frame map, as in the hand-built project.

Each set has its own project and stamp, so adding or re-decoding a set reruns
only that set.

**Exit criteria:** every set has an EFM image, a `.bsm`, the decode report and
quality JSON. A re-run does nothing.

**As built.** Both exit criteria are met.

- **The run.** It was made on 2026-10-24 on this Mac, by `build-pack.sh
  volcanoes --until set`, two sets at a time, from 07:02 to 09:05: 2 h 3 min.
  - Every set passed its checks and was stamped. The outputs come to 1.7 GB.
  - A re-run finds all five up to date, in about 7 s.
  - The EFM sink took 46–53 s per set, and the dropout analysis 1–2 s.
  - SNR and burst level each took about 1,350–1,430 s with two sets sharing
    the link, and 830–920 s for DS5, which ran alone.
  - The Mac's link to the NAS is gigabit, and it ran at its 120 MB/s
    throughout, so the share's read rate sets the stage's time.
- **The results**, from each set's `quality.json`:

  | Set | Sectors | Not recovered (`.bsm`) | Good | Uncorrectable | Data loss after C2 | White SNR | Black PSNR | Dropouts (count / samples) | Burst |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | DS1 | 162,152 | 139,920 | 22,231 | 2 | 0.0080% | 33.84 dB | 31.91 dB | 306,910 / 5.70 M | 126.4 |
  | DS2 | 162,152 | 139,925 | 22,226 | 7 | 0.0244% | 33.45 dB | 31.68 dB | 235,780 / 8.42 M | 126.3 |
  | DS3 | 162,148 | 140,346 | 21,796 | 426 | 1.7395% | 33.09 dB | 32.90 dB | 201,712 / 6.69 M | 125.1 |
  | DS4 | 162,152 | 139,926 | 22,224 | 12 | 0.0322% | 32.33 dB | 30.53 dB | 976,165 / 9.09 M | 130.5 |
  | DS5 | 162,151 | 139,933 | 22,217 | 15 | 0.0558% | 32.31 dB | 30.74 dB | 621,260 / 16.80 M | 127.6 |

  - SNR and burst are means over the frames.
  - The EFM sink grades every set POOR, because each has some uncorrectable
    sectors.
  - The EFM figures agree with the hand-built project. DS1 loses 0.0080% after
    C2 in both. DS3 is again the outlier, at 1.74% against 1.84%, and its image
    is again a few sectors shorter than the others.
  - Phase 4 weighs all of this; nothing here selects or drops a set.

- **A decode-orc fix carried here.** At the pinned `31d22e6` (and on `main` at
  `706b5f3`), the EFM sink in data mode crashes on macOS (SIGTRAP) within a
  second of starting, on any input.
  - The cause is in `Data24ToRawSector::waitingForSync()`. Once it has dropped
    the bytes before a sync pattern, it counts the flags of a whole sector even
    when fewer than 2,352 bytes are left, reading past the end of two vectors.
    libstdc++ lets that read pass; macOS's hardened libc++ traps it.
  - `patches/decode-orc-efm-sync.patch` waited for the rest of the sector
    instead, applied by `flake.nix` to the pinned decode-orc. It went when
    decode-orc `4d54969` brought the same fix (decode-orc#342).
  - `stage_input_tool` adds each `patches/<input>-*.patch` to the tool's stamp
    line, so changing a patch makes the stages that use the tool stale.
- **Two projects per set, not one.** `--process` triggers every sink in a
  project, and the SNR and burst-level sinks each read the whole decode. In one
  project, processing the EFM sink would also run both analyses, which
  `tools run` then repeats. So each disc commits:
  - `discs/<disc>/set-efm.orcprj` (source "Disc", sink "EFM"), run with
    `--process`;
  - `set-quality.orcprj` (source "Disc", sinks "SNR", "Dropouts" and "Burst"),
    each sink run with `tools run --json --quiet --csv`.

  Every set shares the two. Each run copies them into
  `orc-<rev>/sets/<DS>/` and sets the source's `input_path`, relative to the
  project file, and the EFM output with `nodes set`.
- **Outputs, all stamped:**
  - `<ds>_efm.dat`, `.dat.bsm` and `.dat.txt`;
  - `snr.csv`, `dropouts.csv` and `burst.csv`, one row per frame;
  - `quality.json`: the EFM report's figures (assessment, sectors good,
    corrected and uncorrectable, C1/C2, data loss, missing sections) and each
    analysis's summary statistics;
  - `check.txt`.

  Each tool's raw JSON and log, the two projects and `efm.log` stay beside
  them, unstamped.
- **The checks:**
  - The EFM sink exits 0, and its report says `Result : SUCCESS`.
  - The image is a whole number of 2048-byte sectors, and the `.bsm` exists.
  - Each analysis reports `success` over all the decode's frames, and all
    three see the same number.

  How much was recovered, and how clean the picture is, are evidence for
  phase 4, recorded but never failed.
- **The stamp:** the decode's stamp, decode-orc's rev and patches, and both
  project files.
- **The decode stage now also requires `.dropouts.meta`**, which the dropout
  analysis reads. The stamped decodes already have it, so they stay up to
  date.
- **`SET_JOBS=2`** in `disc.conf`. Sets run two at a time, and each set's
  console lines carry its id.
- **Timings on DS4, read over NFS on this Mac:**
  - The EFM sink took 49 s for the whole side. It recovered 22,226 sectors
    with 12 uncorrectable and 0.03% data loss after C2. The image is 162,150
    sectors, 139,926 of them in the `.bsm`, most of them the span before
    picture #47000 that carries no EFM data.
  - The dropout analysis reads only `.dropouts.meta` and takes about a second.
  - SNR and burst level each read the whole 76 GB CVBS, so the share's read
    rate sets their time. SNR over all 54,003 frames of DS4 took 841 s (about
    91 MB/s) at 14% CPU, so a set takes about half an hour. Re-measured at decode-orc 2611e5b (2026-10-26) on Community
    South, three sets at a time over the 10G link: SNR over DS4's whole side
    took 576 s, against 564 s for the same run at f7f3094, so the faster
    passes change nothing here and the share's read rate still sets it
    (about 130 MB/s for each of three readers). The whole stage, eleven sets,
    took 72 minutes, against about 81 at f7f3094.
- **Tested** on a throwaway disc: DS4 and DS5, 400 frames each from picture
  #47000, under `.work`.
  - Both sets passed and were stamped, and a re-run did nothing in 3 s.
  - `--force set:DS4` redid DS4 alone.
  - A broken template made both sets stale, built neither, and stamped
    neither.

### Phase 3: Map, align and compare every set

The stack template is filled in with **all** the sets, then run with
`orc-cli tools refresh <prj> --dry-run --json`:

- The **Disc Mapper** on each set gives:
  - `ranges`;
  - padding frames, split-field frames and duplicate choices;
  - a failure (exit 6) for a set that cannot be mapped, which names the set
    and excludes it.
- **Source Alignment** gives:
  - offsets;
  - each source's noise;
  - **pressing groups** (with all 5 sets, above the minimum of 4);
  - **soft-source warnings**.

The report is kept as `analysis.json`. The frame maps and offsets are also
committed, as `discs/volcanoes/framemaps/<DS>.ranges` and `alignment`, so a
change in mapping shows up in review. Nothing is processed in this phase.

**Exit criteria:** `analysis.json` covering every set, and committed maps.

**As built.** The `map` stage, under `orc-<rev>/map/`. Both exit criteria are
met once `discs/volcanoes/framemaps/` is committed.

- **Its own project.** `discs/<disc>/map.orcprj` holds every set, not
  `stack.orcprj`, which holds only the selected ones.
  - Each source is labelled with its set id, and its frame map "`<set>` map".
    Both feed one "Align".
  - The refresh tools are recorded with `tools refresh-config`.
  - There is no sink.
  - The stage copies the project beside its outputs, points each source at
    its decode with `nodes set`, and runs `tools refresh --json`. That run
    is not a `--dry-run`: it saves into the copy, so the mapped and aligned
    project opens in the GUI. Nothing is processed.
- **A set that cannot be mapped** stops the stage, which names it. It is
  dropped by deleting its source and frame map from `map.orcprj`. The stage
  maps whatever sets that project names.
- **Outputs:**
  - `analysis.json`;
  - `refresh.json`, decode-orc's report;
  - `framemaps/<set>.ranges`, one entry per line, 0-based as the project
    stores them;
  - `framemaps/alignment`, each set's padding;
  - `check.txt`.

  The frame maps are copied into `discs/<disc>/framemaps/`, and the stage
  says when they differ from the committed copies.
- **The stamp:** the decode stamps, decode-orc's rev and patches, and
  `map.orcprj`.
- **Parsing.** (Since decode-orc 2611e5b, on branch 20261026-001, nothing is
  parsed: each Align input has an `info` item whose `data` holds its figures,
  picked by `.data.source`, and Align's `statistics` carry the comparison's
  and the alignment's. What follows is how it was before.) Source
  Alignment's capture comparison exists only as summary text, so
  `analysis.json` parses it. At the pinned `31d22e6` the refresh
  report also leaves Align's `statistics` empty: the first picture, the frame
  coverage and the pressing count. Those are read from the summary as well,
  and the report's own figures are used whenever it carries them. With a
  single pressing the summary names no group, and every set compared is given
  pressing A.
- **Time.** The Disc Mapper reads every decode in full, one after another:
  57 minutes for the five sets over NFS, about 11 minutes a set.
- **The results:**

  | Set | Frames | Padding (gaps) | Split-field dropped | Duplicates | Unmappable | Noise σ | 5–6 MHz |
  | --- | --- | --- | --- | --- | --- | --- | --- |
  | DS1 | 54,002 | 17 (17) | 4 | 0 | 14 | 8.6 | 1.00 |
  | DS2 | 54,002 | 39 (25) | 1 | 0 | 39 | 9.7 | 1.02 |
  | DS3 | 54,001 | 10 (10) | 3 | 1 | 10 | 9.5 | 0.99 |
  | DS4 | 54,002 | 14 (13) | 3 | 0 | 12 | 11.0 | 1.00 |
  | DS5 | 54,002 | 14 (13) | 5 | 0 | 11 | 11.7 | 0.99 |

  - Every set's lead-in and lead-out frames are kept.
  - Every alignment offset is 0. Output frame 1 is picture 0, the kept
    lead-in frame, and all 54,002 frames have 3 or more sources.
  - All five sets come from **one pressing**, and none is soft.

### Phase 4: Pressing and outlier selection

Not every set necessarily shares a pressing. Two mechanisms deal with that.

**Stacker weighting.** The `Weighted` stacker already copes with mixed
pressings, by weighting each pressing about once. So a second pressing is not
automatically an outlier.

**Removing sets.** Removing a set is still sometimes the better result:

- a soft capture chain, which blurs the stack;
- a capture that is badly damaged.

A set is never dropped for being alone in its stamper group, or for a high
`noise_sigma`. A set alone in its stamper group usually adds the most.

On the EFM side the problem is sharper. A sector that differs between
pressings is a real difference in content, not damage, and mixing pressings
in one vote can produce an image that matches neither.

The evidence for each set, all produced by the earlier phases:

| Evidence | Source | Points to |
| --- | --- | --- |
| Stamper group, what the set adds (`stack_sigma_without`, `weight_share`) | Source Alignment capture comparison (phase 3) | Which sets to keep: the higher, the more the set adds |
| Noise σ | Source Alignment capture comparison (phase 3) | Nothing on its own |
| Soft at 5–6 MHz | Source Alignment warning | Exclude from the video stack |
| Mean white SNR, black PSNR, dropout totals, burst | Analysis sinks (phase 2) | Ranking; damaged capture |
| Padding, split-field frames, unmappable stretches | Disc Mapper (phase 3) | Player trouble; coverage |
| User code, Amendment 2, CX, first/last picture, lead-in/out | Disc Mapper's disc identity (VBI, `map` stage) | Hard pressing difference |
| Pairwise sector agreement, systematic dissent | `vfs-stacker --dry-run --show-conflicts` over all EFM images | Data version or pressing |
| C1/C2 and sector loss | EFM reports (phase 2) | EFM ranking |

`compare-sets.sh` gathers this evidence into one readable report on the
decodes share. It makes **no** selection. The sets rarely change, so the
selection is decided once, **by a person reading the results**, rather than
by rules in the scripts. The video and VFS selections are decided
**separately**, because a set can be good for one and bad for the other:

- **Video:** every set of the chosen content version, minus any that is
  soft, unmappable, badly damaged, or covers too little of the side. Read the
  sets in `video_by_contribution` order when deciding what to drop. A set
  whose `stack_sigma_without` is within 0.01 of the stack's σ adds almost
  nothing, and may be dropped to save time.
  **Order:** the suggested reference first (`suggestedReference`; it sets the
  stacker's sample grid), then the rest by what each adds.
- **VFS:** every set of the chosen pressing, minus any whose EFM is too
  damaged to vote usefully. They are ordered best first, since
  vfs-stacker breaks split votes towards its first input.

Whatever is decided, the outcome is one set of inputs for the title's one
output. An outlier is dropped, with its reason recorded. It is not kept as
the start of a second output. If the sets hold more than one content
version of the disc, **the version with the most available sources is
used**, and every set of the other versions is dropped, from both the video
and the VFS stack. The content version is the only basis for choosing
between them, and two things tell it:
- the disc identity (user code, Amendment 2, CX, side);
- vfs-stacker's systematic dissent.

Picture quality and EFM loss decide which sets to drop *within* the chosen
version, never which version to use. Source Alignment's stamper groups are
not versions: a stamper group is the discs whose noise one stamper recorded,
and two stamper groups of one title hold the same content. Stamper groups
matter to the EFM vote only through vfs-stacker's own evidence, not through
Source Alignment.

If two versions have the same number of sources, the report says so and
the choice is made by hand.

The decision goes into `discs/volcanoes/selection.yaml`, with a short reason
for every exclusion, and is committed. The video selection is also built into
the committed stack project (above). Later phases read only the committed
files. The report is regenerated when its inputs change, but it never changes
the selection.

Volcanoes already gives reason to look closely:

- DS4 and DS5 are both captures dated 2026-05-17, while DS1–DS3 date from
  2019–2022.
- In the hand-built project, DS3's EFM lost 1.84% after C2 (DS1: 0.008%),
  and its image is 8 KiB shorter than DS1's or DS2's.

This phase is what tells capture damage from a different pressing.

**Exit criteria:** a committed `selection.yaml`, with the video sets, the VFS
sets, their orders, and the reason for every exclusion.

**As built.** The report is built, and `selection.yaml` is decided from it
(approved 2026-10-24): all five sets in both stacks, video DS1 DS3 DS2 DS4 DS5 (by
noise) and VFS DS1 DS2 DS4 DS5 DS3 (by data loss), with nothing dropped.

- **No `compare-sets.sh`.** The report is a stamped stage of
  `build-pack.sh`, `compare`, between `map` and `select`, under
  `orc-<rev>/compare/`. It is regenerated whenever its inputs change: the set
  and map stamps, decode-orc's rev and patches, and vfs-verifier's rev.
  - It writes `report.txt` to read, `compare.json` (the same evidence, by
    set), `metadata/<set>.yaml`, `vfs-stacker.txt` and `check.txt`.
  - It fails only when a measurement could not be made. What the evidence
    says is for the person reading it.
- **The disc metadata.** (Since decode-orc 2611e5b, each set's Disc Mapper
  reads the disc identity over the whole side, by the same vote that builds
  the video sink's document, and the compare stage takes it from the `map`
  stage: no clips, no `metadata/`, and the stage takes seconds. Three values
  differ from the clips': the sound mode reads `future_use` not `mono`, the
  Amendment 2 video standard false not true, and the status agreement
  0.80–0.81 not 0.90–0.91, because the status word changes within the side
  and the clips read only its ends. What follows is how it was before.)
  decode-orc decodes the user code and the programme
  status only for the video sink's embedded document. So the stage runs a
  clip of each decode through a video sink: its first and last 250 source
  frames, with the `mono` decoder and `mkv-ffv1`. It keeps the clip's
  `orc-disc-metadata.yaml` and deletes the clip.
  - That takes about 12 s a set.
  - It compares the fields the disc states about itself.
  - The first and last picture, lead-in and lead-out are reported per set.
    They depend on the capture too: DS3's decode opens on two frames with
    stray picture numbers, and stops before its lead-out.
- **The EFM comparison** is `vfs-stacker --dry-run --show-conflicts` over every
  set's image, in `map.orcprj`'s order. It takes about 20–70 s.
- **The `select` check.** `select` is still unstamped and decided by hand, but
  once `selection.yaml` exists it must hold to these rules, or `status` calls
  it invalid and the build stops there:
  - each of `video` and `vfs` lists its `sets`, each from `map.orcprj`, each
    once: the video sets the suggested reference first (it sets the
    stacker's sample grid), then by what each adds; the VFS sets best first;
  - every other mapped set is listed under `dropped`, with a `reason`.

  It also records the `pressing` chosen, which names the content version.
  When the first video set is not the compare report's suggested reference,
  the `select` line of `status` carries a warning, and the `video` stage
  prints it. It is not a failure.
- **The rules changed at decode-orc 2611e5b (2026-10-26).** The stacker and
  Source Alignment now measure noise on flat blocks only, fit stamper groups
  and families, and report what each set adds (`stack_sigma_without`). Under
  the old rules, "use the pressing with the most sources" and "drop a set
  alone in its pressing", Community South's selection dropped DS3, DS5 and
  DS11, which the new comparison finds are the three sets that add the most:
  each is the only set, or one of two, carrying its stamper's noise. A
  stamper group is now evidence of shared noise, not of content, the video
  sets are ordered suggested reference first and then by what each adds,
  and noise σ alone decides nothing.
- **decode-orc 1a152d6 (2026-10-27)** answers the feedback from the
  Community South run (its `docs-tech/decode-script-feedback-response.md`):
  - **The suggested reference** goes to the set that adds the most when
    padding differs by 10 frames or fewer, and a next choice is given
    (`referenceRunnerUp`). The compare report shows both, with what each
    adds and its padding, so a close call shows as one. Volcanoes' suggested
    reference becomes DS1, the committed order, with DS4 next.
  - **White SNR** read the white bar's rising edge as well as its flat top
    (PAL line 19, from 12 µs; now from 14 µs). The old figures were 4–6 dB
    low and depended on the stack's first set, which explains Community
    South's fall from 31.58 to 30.62 dB. White SNR is not compared across
    that revision; black PSNR is unchanged and can be.
  - **Source Alignment** samples the 16 frames the stacker does, so the two
    find the same stamper groups: four on Community South, with DS6, DS9 and
    DS10 a group of their own, from the same mother as group A.
  - **Each `weights` record** names the pair the noise model fits worst
    (`worstPair`, `worstMisfitPercent`). The video stage and the pack report
    give it as the reason for a block stacked with equal weights. A set
    under a quarter of an even share of the weight that shares a family
    with other sets is said to share their noise.
- **The evidence for Volcanoes.** All five sets are one pressing, on every
  count:
  - **Source Alignment:** one stamper group.
  - **Disc metadata:** every set reads the same: CAV side 1, 12 inch, user
    code 1986, CX off, Amendment 2 present.
  - **EFM content:** all ten pairs of images hold the same bytes wherever both
    recovered a sector, and stacking all five is GOOD, with nothing the
    filesystem needs missing.

  Within that pressing:
  - **Video:** none is soft. Noise orders the sets DS1, DS3, DS2, DS4, DS5. The
    2026 captures, DS4 and DS5, are the noisiest, and have the most dropouts.
  - **VFS:** DS3 loses 1.74% after C2. The others lose 0.06% or less, and
    their data loss orders them DS1, DS2, DS4, DS5.

### Phase 5: Stack the video

The stack template is filled in with the selected video sets. Its stages are:

- one CVBS source per set, in order;
- a Frame Map per set (Disc Mapper refresh);
- Align (`pad_for_alignment`, Source Alignment refresh);
- Stack: `Weighted`, `reject_sigma` 5, `sample_align` on, audio `Mean`, EFM
  `Disabled`, `still_frame_stacking` on;
- DOC: `match_chroma_phase` on;
- Band: Picture Band Limit;
- Equalise: Channel Equalise (since 7995d1f), on the CAV PAL sides with the
  edge smear;
- Video Out: `mkv-ffv1-bt601`, `display_aspect_ratio` `auto` (`4:3` before
  decode-orc 6e8e467), the disc's
  chroma decoder, audio, chapters, disc metadata at `map` detail,
  `noise_reduction` 0, output `volcanoes_stack.mkv`.

**Since decode-orc 2611e5b (branch 20261026-001, 2026-10-26).**
- **Repeats.** The Stacker stacks repeats (`still_frame_stacking`): a
  picture held over several frames is stacked across them as well as across
  the sets. On held pictures that is most of what stacking gains: on the
  Community South test card the whole-picture temporal σ falls from 3.7 (the
  f7f3094 pack) to 0.64, against 0.49 for the reference stack.
  `still_frame_search` (24 by default; 50 measured the same),
  `luma_level_match` and `chroma_gain_match` (on) are left at decode-orc's
  defaults, so the projects do not store them.
- **The decoder schedule.** Video Out takes the disc's `VIDEO_DECODER` and
  `VIDEO_DECODER_SCHEDULE`. A side with both motion and stills uses
  `decoder_type` `multiple`, with a schedule of picture ranges for the
  motion sequences. The ranges are the side's known content, given by a
  person, for the stills as well as the motion. They replace the earlier
  `transform2d, held:transform3d`, which let the stacker guess where a
  picture was held: 3D is about 1 dB better on held pictures and 2.7 dB
  worse on single-frame stills. Since decode-orc 7995d1f the stills ranges
  and the default take `palstill` instead of `transform2d`. A side with no
  ranges yet (the Apple Visual Almanac) takes a `held:` schedule until a
  person gives them. The City discs' ranges were given (2026-11-22) as
  source frames, 1-based, of one set per side, and are put on the sink's
  frames through that set's frame map and alignment. The schedule counts the
  sink's frames 0-based; on a CAV side whose address map is one run with
  picture p on frame p, the picture ranges are the frame ranges. The table
  below gives each side's decoder.
- **Since decode-orc 7995d1f (2026-11-05)**, the schedules follow
  decode-orc's guide, Decoding the Domesday discs:
  - **`palstill`** takes the stills, where `transform2d` did. It is the PAL
    Still decoder, made for single-frame stills: it decodes each frame from
    its own two fields as one picture. On videosynth's test stills its ΔE
    is 3.48 on a town map, against 4.83 for `transform2d`. It is about 2.6
    times slower than `transform2d`.
  - The manual ranges stay as they were, with `palstill` in place of
    `transform2d`.
  - The City discs, until their ranges were given (2026-11-22), took
    `palstill, held:transform3d`. `held:` is stricter than the guess the
    old schedule made: it gives a frame to `transform3d` only where the
    Stacker found the picture held for at least 4 frames either side, the
    reach of the 3D filter.
  - The guide's caveat: on a low-noise stack of many captures, `transform2d`
    can be about 0.2 ΔE better on dense maps and fine-detail photographs.
    That applies to Community North and South and National A. The guide
    suggests comparing the two on a few dense map frames there.
- **Channel Equalise (since 7995d1f).** The CAV PAL masters carry an edge
  smear: a trail after each sharp edge, about a quarter of the step,
  decaying over a third of a microsecond.
  - "Equalise" goes after Band, where the guide puts it: after the Stacker
    and Dropout Correction, beside Picture Band Limit.
  - The video stage runs Channel Calibration on the stack just before
    processing it, which reads field 1 line 19 at the stage's input. It
    applies the result and notes it in `check.txt` and `video.json`.
  - Where it finds no smear, `smear_fraction` 0 passes every frame
    unchanged.
  - Volcanoes and National B have no Equalise: the guide's calibration
    reads no smear on either. Dragon's Lair has none either: the stage is
    PAL only.
  - A trial on City Financial 2's stack read 0.096 with a time constant of
    4.83 samples, in one of its three windows. The guide gives about 0.24
    and 6.1 for the Domesday sides.
- **Noise reduction** stays off by default. The selection's owner may set
  `video.noise_reduction` (dB) in `selection.yaml`; it is applied in
  `still_only` mode, which averages only across held frames and has no
  spatial fallback, so every single-frame still stays exactly as stacked.
  6 dB is the setting measured on the card. It is a presentation choice, to
  check on vp415e first. `full` mode is never used on a disc of stills: its
  own continuity test can blend related map stills into each other.

The decoder is set **per side** in `discs/<disc>/`, by content, because the
sides of one disc can differ: EcoDisc side 1 is stills, but side 2 is a TV
programme.

| Disc / side | Content | Decoder |
| --- | --- | --- |
| Volcanoes | Motion, then stills (AIV still-frame sets) | By picture: `transform3d` 1–46750 and 47601–49200, `palstill` 46751–47600 and 49201–54000 |
| Domesday National A | Stills (photos, maps, surrogate walks), with motion at each end | By picture: `transform3d` 1–801 and 40841–54000, `palstill` 802–40840 |
| Domesday Community North | The same | By picture: `transform3d` 1–3200 and 44381–54000, `palstill` 3201–44380 |
| Domesday Community South | The same | By picture: `transform3d` 1–3200 and 44981–54000, `palstill` 3201–44980 |
| Domesday National B | Motion (the CLV side) | `transform3d` on every frame |
| EcoDisc side 1 | Motion, with still sections | By picture: `transform3d` 1–4750, 6649–53520 and 53551–53800, `palstill` 4751–6648, 53521–53550 and 53801–54000 |
| EcoDisc side 2 | A TV programme (motion) | `transform3d` |
| City Culture 1 | Motion, then stills | By frame: `transform3d` 96–32965, `palstill` 32966–44004 |
| City Culture 2 | Motion, then stills | By frame: `transform3d` 96–31353, `palstill` 31354–39105 |
| City Financial 1 | Motion, stills, motion | By frame: `transform3d` 96–29579 and 38951–53982, `palstill` 29580–38950 |
| City Financial 2 | Motion, a short still section, motion | By frame: `transform3d` 96–716 and 931–52522, `palstill` 717–930 |
| North Polar | Mostly motion | `transform3d` |
| Apple Visual Almanac (both sides, NTSC) | Stills, video and film | `ntsc2d, held:ntsc3d`, until ranges are given |
| Countryside side 1 | Motion, with a still section | By picture: `transform3d` 1–5999 and 11500–54085, `palstill` 6000–11499 |
| Countryside side 2 | Stills, with motion at each end | By picture: `transform3d` 1–850 and 31001–51000, `palstill` 851–31000 |

This is a content decision, not a measurement. It is confirmed by a person
when a disc is added, and recorded in its configuration.

The project has no EFM sinks, so stacking never repeats phase 2. It is run
with:

```bash
orc-cli tools refresh volcanoes.orcprj --json --process > stack.report.json
```

The refresh regenerates the maps and offsets from the captures. The script
then checks that they match the ones committed in phase 3, and stops if they
do not. The stamp covers:

- the selection;
- the decode stamps of the chosen sets;
- the committed maps;
- the decode-orc rev;
- the project parameters.

**Checks** (vp415e's load-time rules, plus coverage):
- **Container:**
  - FFV1, `yuv422p`, 8-bit, 720×576, exactly 25/1;
  - the BT.601 sample aspect, 128:117 (16:15 for 4:3 before decode-orc
    6e8e467), with the coded size still 720×576;
  - every packet a keyframe, counted across the whole stream;
  - audio is 48 kHz FLAC.
- **Metadata attachment.** `check-disc-metadata.py` implements the spec's
  reader in the dev shell's Python, so it reads the document the way vp415e
  does, and fails the pack on any of the following:
  - **Locating and versioning.** The attachment must be found by filename
    and MIME type and extract cleanly (`ffmpeg -dump_attachment:t:0 …`).
    `format` must be `orc-disc-metadata`, `format_version` must be a quoted
    string with MAJOR 1, and `ORC_DISC_METADATA_VERSION` must equal it. A
    newer MINOR passes with a note.
  - **Video.** `video.system` must be `PAL`, `frame_rate_exact` `[25, 1]`,
    and `fields_per_frame` 2. `frame_count` must equal the stream's frame
    count.
  - **Disc.** `disc.format` must be `CAV` for Volcanoes (`CLV` for National
    B), with the expected `side`. `user_code`, `cx_enabled`, `amendment2` and
    `confidence.agreement` go in the provenance file. The user code and
    Amendment 2 flags must also match the chosen pressing's evidence from
    phase 4.
  - **Address map.** Both set encodings are decoded, and the run arithmetic
    is applied to every file frame.
    - The `kind` must match the disc format, and `source` must be `biphase`.
    - Every picture 1–54000 must resolve to exactly one file frame, with no
      address claimed by two frames and none missing.
    - Any addresses beyond the programme range, and every run break (an
      address discontinuity), are listed.
    - `unnumbered` should be empty on a PAL CAV video disc, since there is no
      pulldown; if it is not, the frames are listed.
    - `undecoded` is reported with frame ranges. It measures how well the
      stack's VBI read, and should be no worse than the best single set.
    - `unmapped` may cover only lead-in and lead-out frames.
  - **Events.** `lead_in` and `lead_out` must be present, and the
    `stop_codes` are listed. For a CLV side with chapters (National B),
    `chapters` must be present and in order.
  - **Raw VBI.** Detail stays at `map`, so there is no `raw_vbi` block in
    the pack.
- **Stacker log:**
  - each source's σ and its share of the weight are recorded in the
    provenance, so a set that ends up with almost no weight is visible.

**Baseline.** Compare the result with the hand-built three-set
`vp415e_projects` mkv on:
- frame count;
- address-map gaps;
- dropout totals.

A five-set `Weighted` stack should be no worse anywhere.

**Exit criteria:** `volcanoes_stack.mkv` passes every check, and a re-run does
nothing.

**As built.** Both exit criteria are met, for the drafted selection.

- **No refresh.** The stage does not run `tools refresh`. A refresh would
  read every decode in full again, about an hour, only to find the maps the
  `map` stage already found. Instead:
  - the frame maps and the alignment are set from the committed
    `discs/<disc>/framemaps/` with `nodes set`;
  - the stage first checks that those files are still byte for byte the
    `map` stage's own;
  - for a subset of the mapped sets, each padding is lowered by the least
    among them. Only `pad_for_alignment` is accepted.
- **`discs/volcanoes/stack.orcprj`** labels each source with its set id and
  each frame map "`<set> map`", as `map.orcprj` does, followed by "Align",
  "Stack", "DOC" and "Video Out". Its sources must be the selection's video
  sets, in order, or `status` calls the project invalid.
- **The stamp** covers:
  - the decode stamps of the chosen sets and the `map` stamp;
  - each chosen set's committed frame map, and the alignment;
  - the video sets and their order: only the video half of the selection, so
    reordering the VFS sets does not restack;
  - the project and the decoder;
  - decode-orc's rev and patches;
  - `lib/check-disc-metadata.py`;
  - the expected disc: the format, side and picture range from `disc.conf`
    (`DISC_FORMAT`, `DISC_SIDE`, `DISC_PICTURES`), and the user code and
    Amendment 2 that the chosen sets read in the `compare` stage. These are
    recorded as values, so rerunning `compare` alone does not restack;
  - the baseline's path.
- **Outputs:**
  - `volcanoes_stack.mkv`;
  - `metadata.yaml`, the document from the mkv;
  - `video.json`: the container's figures, the metadata summary, each set's
    noise and weight, and the baseline's figures;
  - `check.txt`.

  The project, the stacker log and the raw check outputs are kept beside them,
  unstamped. Once `video` is stamped, old `orc-<rev>` versions are pruned to
  two.
- **`check-disc-metadata.py`** is run with `pack-python`, a new dev-shell
  command: Python with PyYAML. It isn't `python3` because ld-decode's own
  Python comes first on the PATH.
  - The document is taken from the mkv by its filename, and the probe also
    confirms the MIME type.
  - At an undecoded frame, a picture counts as resolved through the run
    arithmetic, since the frame still advances the count, and such frames are
    listed separately.
  - It cannot test "`undecoded` no worse than the best single set": no stage
    reads a whole set's VBI. It is compared with the baseline instead.
  - Dropout totals can't be read from an mkv, so they are left out of the
    baseline comparison.
- **The run:** 2 h 20 min on this Mac, over NFS. The video sink makes two
  passes, each reading all five decodes and stacking them:
  - the VBI pre-scan for the disc metadata took 83 min, about 11 fps;
  - the decode and encode took about 58 min, about 15 fps.

  The gigabit link ran at its 120 MB/s, and orc-cli used about one core, so
  the share's read rate sets the time.
- **The result** passes every check:
  - 54,002 frames, all keyframes;
  - FFV1 `yuv422p` 8-bit at 720×576 and exactly 25/1, display aspect 4:3
    (sample aspect 16:15);
  - FLAC stereo at 48 kHz, 24-bit;
  - CAV side 1, user code 1986, Amendment 2 present, CX off;
  - one run, with every picture 1–54000 resolving to one frame;
  - lead-in and lead-out are one frame each, and they are the only unmapped
    frames.

  Against the hand-built three-set stack, the frame count and runs are the
  same, and there are **7 undecoded frames against 11**. The mkv is
  19.07 GB.
- **The mkv is lossless only as an encoding.** FFV1 and FLAC are lossless,
  but `mkv-ffv1-bt601` is a player format. It decodes chroma, resamples
  each line's 946 samples to 720 and stores 8-bit 4:2:2. A full-signal master
  (`mkv-ffv1`, 4fsc) would need a second sink, at the cost of one more full
  read.
- **The stacker's weights need a look.** The log has 25 measurements. Over
  frames 0–36999 and 47500 onwards the weights follow the noise, with one
  pressing found. But between frames 37000 and 46499, the `Weighted`
  stacker splits the five sets into two to five "pressings", block by block.
  Each "pressing" then counts about once, so in places one set carries almost
  all the weight. For frames 38000–38499, DS1 has 98% at σ 0.8, and DS4's σ
  reaches 32–38.
  - Every phase 4 measure finds one pressing, so these groups are not
    pressings. They look like the measurement failing on that stretch of the
    disc, possibly because of its content, or because the sets differ there.
  - The mean shares are DS1 36%, DS2 27%, DS5 14%, DS4 12% and DS3 11%.
  - The checks still pass, but the split costs picture quality. Re-stacking
    two blocks with only `mode` changed, and measuring mean white SNR after
    Dropout Correction:

    | Frames | Best single set (DS1) | `Weighted` | `Mean` |
    | --- | --- | --- | --- |
    | 29000–29499 | 34.38 dB | 36.46 dB | 36.43 dB |
    | 38000–38499 | 34.40 dB | 34.89 dB | 36.21 dB |

    Where the grouping holds, the two modes are the same. Where it splits,
    `Weighted` is barely better than DS1 alone, about 1.3 dB below `Mean`.
    In that block DS4's own black PSNR drops to 26.4 dB, against 30.6 dB in
    the normal block, which may be what breaks the pairwise test.
  - This is a decode-orc problem:
    [decode-orc#344](https://github.com/decode-orc/decode-orc/issues/344).
    The stack stays as built until it is fixed; repinning decode-orc then
    rebuilds the video stage. Until then, the stretch from frame 37000 to
    46499 of the Volcanoes stack is a little noisier than it should be.
  - **Fixed in decode-orc `4d54969`.** The rebuild of 2026-10-25 finds one
    pressing over the whole side, splits no block, and keeps every set's
    weight between 9% and 29%.
- **DS3 is alone in its pressing, and stays in `Weighted` (decided
  2026-10-25).** After the fix, `Weighted` gives DS3 9–16% of the weight
  from frame ~25000, while the SNR analysis and the active picture's
  still-repeat noise both rate it at least as clean as DS1. Reported as
  [decode-orc#347](https://github.com/decode-orc/decode-orc/issues/347), and
  closed as won't fix, with the cause:
  - Every disc shares about 55 units (low-passed luma variance) of noise
    recorded before pressing. DS1, DS2, DS4 and DS5 share about 6 more, a
    stamper's, that DS3 does not carry. So DS3 is a second pressing,
    though Source Alignment reports one.
  - Pair differences cannot tell a lone pressing from a noisy disc, so the
    stacker weights DS3 down. Its instructions advise `Mean` for such a
    set.
  - On frames 38000–38499, white / black dB: as built (DS3 10%) 36.39 /
    30.62; `Mean` (20%) 36.53 / 30.91; DS3 forced to 40% 36.64 / 31.39.
  - The stack is kept as built: `Weighted`, all five sets, accepting that
    small loss. The quality stage's `Mean` SNR and the report's gain graphs
    show it.

### Phase 6: Stack and verify the VFS image

1. Run `vfs-stacker -o volcanoes_stack.dat <selected EFM images, best first>`
   with the default majority consensus. Log in full and parse `RESULT`.
2. Run `vfs-verifier volcanoes_stack.dat` and parse its summary.
3. Apply the bit-perfect test above. If it passes, record the image's SHA-256
   and size in `discs/volcanoes/pack.sha256`, and check every later run
   against it.
4. If it fails, report:
   - which sectors are still bad;
   - which captures cover them;
   - whether each lies in an allocated ADFS object or in free space.

   Losses in free space do not matter to the emulator; losses in objects do.
   The options are to:
   - capture again;
   - decode the EFM span again with different settings (for example
     `doubt_erasure_threshold`);
   - try `efm_stacking: Confidence` as one more candidate image for
     vfs-stacker (experimental);
   - accept an `INCOMPLETE` pack, whose `.bsm` vp415e serves as MEDIUM ERROR.

   The chosen option is recorded in `selection.yaml`.

**Baseline.** Compare with the hand-built
`vp415e_projects/Volcanoes_output/volcanoes_stack.dat` and its `.bsm`:
- There should be no more bad sectors than in the hand-built image.
- Any sector recovered by both images should hold identical bytes. If not, the
  cause is either a pipeline bug or a pressing difference, and it must be
  explained before the pack ships. Once explained, the sectors go in
  `vfs.baseline_differs` in `selection.yaml`, with the reason; the check then
  passes only if exactly those sectors differ. vfs-stacker names at most 20
  conflicts, so the stage finds the differing sectors by comparing the two
  images itself (`lib/vfs-differing.py`). Community South's baseline holds
  damage the sharp pressings share in 21 sectors (phase 8).

**Exit criteria:** a `.dat`/`.bsm` pair with a recorded verdict and hash.

**As built.** The exit criterion is met: Volcanoes' image is bit-perfect, and
its hash is recorded in `discs/volcanoes/pack.sha256`.

- **The stage** stacks the selection's VFS sets, best first, with
  `vfs-stacker -o` and its default majority consensus. It then runs
  `vfs-verifier` on the result, and `vfs-stacker --dry-run` over the result
  and the hand-built image (`VFS_BASELINE` in `disc.conf`). Neither tool
  exits non-zero for a bad image, so all three logs are parsed. The stacker
  also writes a debug log, which is where it lists every still-bad run past
  the first 20.
- **The bit-perfect test** is the one above, revised. As first written it
  asked for an empty `.bsm` and for no sector taken from a single capture.
  Neither can hold on these discs:
  - 139,918 of Volcanoes' 162,153 EFM sectors are bad in every capture: 146
    before the filesystem and 139,772 in free space;
  - one free-space sector was recovered only by DS3.

  So the test asks only about the sectors the filesystem needs. It is checked
  as three lines in `check.txt`.
- **A failing image** stops the stage. It is not stamped, and `check.txt`
  lists:
  - each needed sector still bad, with the object it falls in;
  - for every mapped set, including any left out of the VFS stack, how many
    of those sectors its own image reaches and recovers.

  If the losses are to be accepted (step 4), `vfs.accept: incomplete` in
  `selection.yaml` turns the test's failures into notes. The verdict is then
  `incomplete`. No other key is needed: the other options change the
  captures, the decodes or the set projects, which are already stage inputs.
- **A needed sector on one capture.** An image can be whole, with tests 1
  and 2 passed and no vote split, and still fail test 3 because only one set
  recovered some sector the filesystem needs: Countryside Side 2's DS3 alone
  holds 14. `vfs.accept: single-source` accepts that and nothing else; a
  needed sector still bad, or a split vote, still fails. The verdict is then
  `complete`. vfs-stacker counts such sectors but does not say which they are,
  so the stage lists every sector one set alone recovered, from the sets' bad
  sector maps, in `check.txt` and `vfs.json`, and the pack report repeats it.
- **The reference.** The stage writes `vfs.sha256`, the hashes of the `.dat`
  and the `.bsm`, in `sha256sum` form. Once an image has been reviewed, a
  person copies that file to `discs/<disc>/pack.sha256` and commits it; the
  stage never writes to the repo. From then on a stack that differs fails, and
  the message gives the command to record the new hashes if the change is
  expected. The reference is a stage input, so recording it rechecks the
  stack once.
- **The stamp** covers:
  - the set stamps of the VFS sets;
  - the VFS sets and their order, and what the selection accepts (only the
    VFS half of the selection, so reordering the video sets does not
    restack);
  - vfs-verifier's rev;
  - the reference;
  - the baseline's path.
- **Outputs:**
  - `volcanoes_stack.dat` and `volcanoes_stack.dat.bsm`;
  - `vfs.sha256`;
  - `vfs.json`: the verdict, each set's sectors, bad sectors and
    contribution, the stack's figures, the bad sectors by role, the verifier's
    findings and the baseline comparison;
  - `check.txt`.

  The three logs, the debug log and `digest.json` are kept beside them,
  unstamped. Once `vfs` is stamped, old `vfs-<rev>` versions are pruned to
  two.
- **The run** takes about 15 s: the images are 317 MB each. A rerun does
  nothing.
- **The result** is bit-perfect:
  - `GOOD`. The filesystem is located by its validated "Hugo" signature,
    with the free space map checksums correct and the root directory
    consistent, and all 21 objects are free of bad sectors.
  - 22,235 sectors were recovered by agreement and none by consensus. No
    vote was split, and the sets never disagree.
  - Stacking gained 3 sectors over DS1 alone, all in free space.
  - DS4 is missing 4 of the sectors the filesystem needs, which the other
    sets supply.
- **Against the hand-built image**, the two hold the same bytes in all
  22,235 sectors that both recovered, and neither lacks a sector the
  filesystem needs.
  - The only byte difference is the last sector, 162152, in free space. The
    rev8 EFM images stop one sector short of the disc length the filesystem
    gives, so the stacker pads it, empty and listed bad. The hand-built
    sources reached it, and two of them agreed on its content.
  - So this image lists 139,918 bad sectors, one more than the hand-built
    image's 139,917. The plan's "no more bad sectors than the hand-built
    image" is therefore checked as no more of the sectors the filesystem
    needs; the totals are only noted.
- **Two notes from `vfs-verifier`, both also true of the hand-built image:**
  - 12,495 sectors within objects hold blank fill but are not in the `.bsm`.
    Of these, 12,398 are in `DATA2`, 41% of it. vfs-verifier cannot tell
    blank on the disc from lost unnoticed. Wherever two sets recovered the
    same one they agree, so most likely they are blank on the disc.
  - 309 used sectors belong to no object in the root directory. These are
    allocation slack, or objects in subdirectories, which vfs-verifier does
    not descend into.

### Phase 7: Pack assembly

The pack goes in `decode-script/volcanoes/pack/`:

```
volcanoes_stack.mkv
volcanoes_stack.dat
volcanoes_stack.dat.bsm
volcanoes_stack.provenance.yaml
SHA256SUMS
```

- The provenance file records:
  - capture fingerprints;
  - tool revs;
  - the selection with its evidence;
  - per-source stacker weights;
  - the vfs verdicts;
  - the results of every check.

  vp415e ignores it.
- The pack files are hard links (or copies) of the phase 5 and phase 6
  outputs. Nothing is recomputed.
- **Acceptance:**
  - Rerun the phase 5 and 6 checks on the assembled files.
  - Checking a pack on the player is outside the build. Until 2026-11-01 the
    stage waited for a hand check recorded in `discs/<disc>/player-check.yaml`;
    that record and the wait are gone.
- **Installing** is separate and explicit: `install-pack.sh <host>`. It is
  never part of the build. It sets group `vp415d`, directories `2775`, files
  `0644`, and avoids the `rsync -a` group carry-over that `vp415-selftest`
  flags.

**Exit criteria:**
- The Volcanoes pack passes the hand check on the player.
- `build-pack.sh volcanoes` on an unchanged tree does no work.

**As built.** Both exit criteria are met: a rerun on an unchanged tree does
nothing, in about 8 s, and the Volcanoes pack passed the hand check on
2026-10-29.

- **Where the pack goes.** Each pack is a version, `pack-<key>/`, where the
  key covers what it holds: the video and vfs stamps and the stem. The newest
  two are kept, as for every other stage, and `decode-script/volcanoes/pack`
  links to the current one. Some inputs only feed the provenance: the compare
  stamp and `selection.yaml`. They are stamped, but they don't change the
  key, so a change to them restamps the same version.
- **Assembly.** The stage hard-links the three files from
  `orc-<rev>/video/` and `vfs-<rev>/`. The decodes share allows it, so
  nothing is copied. Where it can't link, it copies, and checks the copy byte
  for byte.
- **The checks, again, on the pack's own files:**
  - the mkv: the video stage's checks in full (now `check_mkv`, which both
    stages share). The disc metadata must also be the document the video
    stage checked;
  - the image and its map: the vfs stage's hashes, the reference
    (`pack.sha256`) and the map's parse, plus `vfs-verifier` on the image.

  The rest of those stages' checks are about how the files were made, not
  what they are: the stacker's weights, the baseline comparisons, the vote
  counts. Those checks are carried in the provenance.
- **Outputs:**
  - `SHA256SUMS`: the three files, then the provenance.
  - `volcanoes_stack.provenance.yaml`. It holds:
    - the pack's id and version, and the commit of this repo it was built
      from;
    - each file's size, hash and source;
    - every mapped capture's library path, `sources.sha256` fingerprint,
      decode and place in each stack, or why it was dropped;
    - the locked revisions and narHashes of ld-decode, decode-orc (with its
      patches), vfs-verifier and nixpkgs;
    - `selection.yaml`, and the compare stage's evidence;
    - `video.json`, with the stacker's weights;
    - `vfs.json`, with the verdict;
    - the compare, video and vfs stamps;
    - every check line of the video, vfs and pack stages.
  - `pack.json` and `check.txt`.
- **The pack's id** is the first 16 hex digits of the sha256 of the three
  files' `SHA256SUMS` lines. It names the bytes, not the inputs. The
  provenance is left out of it.
- **Installing.** `install-pack.sh <disc> <host>` takes the disc as well as
  the host. Before copying, it checks the player's side over one ssh call:
  - the media directory is group `vp415d` and mode `2775`, and the user can
    write to it and is in the group;
  - there is room, and `rsync` and `sha256sum` are there.

  The copy uses rsync without `-a`, so no group is carried over, and sends
  the `.dat` and `.bsm` before the `.mkv`. It then sets group `vp415d` and
  mode `0644` on all three files explicitly, since a file rsync skipped keeps
  whatever it had. Finally it checks each file's group and mode as
  `vp415-selftest` does, and every hash against `SHA256SUMS`.

  `--pack` installs another version, and `--dry-run` copies nothing. It never
  uses sudo, and the system `ssh` is used, so the user's own keys apply.
  Tested against a stand-in player (a local directory and an `ssh` shim),
  including:
  - a wrong group on the media directory;
  - a hash mismatch;
  - an unstamped pack;
  - a file left with the wrong group and mode.

  It has not yet been run against the player.
- **The run** takes about 3 minutes. It reads the 19 GB mkv over the share
  once: it hashes the file while the keyframe count reads it, and the two
  reads overlap.
- **The result.** Every check passes on `pack-eb4a40ac049e`, pack id
  `298eb83fe340638a`:
  - mkv `dd11859c…a417`;
  - `.dat` `92b1a0d7…af4b`;
  - `.bsm` `d9922681…d27b`.

  The last two are the reference hashes.

### Phase 8: Roll out to the other discs

Next come the Domesday sides. Their stems are `dd_national_a`,
`dd_national_b`, `dd_community_south` and `dd_community_north`, which
vp415e shows as DD NATIONAL A and so on (the hand-built stacks in the
library keep their old `dd_natA_stack`-style names). Then the other AIV
discs. The differences from Volcanoes:

- **National B is CLV and has chapters.** The Disc Mapper and Source Alignment
  work on timecodes, and the chapter metadata needs its own check. It is
  motion throughout, so its `disc.conf` will set `VIDEO_DECODER=transform3d`
  with no schedule: every frame in 3D.
- **Several captures can make up one side.** A side whose capture was taken in
  more than one pass (the `first picture` column) has passes that must be
  joined before the Disc Mapper runs, or mapped as separate sources.
- **Discs with no EFM** (North Polar) skip phases 2 (EFM part) and 6. Their
  pack is just the mkv, which vp415e plays with SCSI reporting NOT READY.
- **Two-pressing sides.** Community North and National B are known to come
  from two pressings each (decode-orc's stacker study). These are the real
  test of phase 4.

**Under way: Community South** (`discs/community-south`, stem
`dd_community_south`), from its 12 captures, one per Domesday set.

- `decode-community-south.sh` is `decode-volcanoes.sh` with this side's set
  table, the same flags, and two checks changed:
  - the EFM data runs from about picture 1950 to 45040, found from the
    hand-built image's bad sector map (three sectors to a picture), so the
    EFM check runs from picture 2000;
  - DS3's capture stops at picture 53040, so a decode's frame count is
    checked against the last picture its file name gives, not 54000.
- One decode script per pack: Community South's captures are listed only in
  `decode-community-south.sh`, and `decode-domesday.sh` no longer lists them
  (naming the side there points at its script). Its other three sides stay
  in `decode-domesday.sh`, which does not stamp, until each gets a pack
  script of its own.
- The disc's `set-efm.orcprj` and `set-quality.orcprj` are Volcanoes' with
  the names changed; `map.orcprj` holds all 12 sets. `selection.yaml` and
  `stack.orcprj` follow from its compare report, as on Volcanoes.
- The baselines are the hand-built stack in
  `vp415e_projects/CommunityS_output` (DS4, DS6, DS8 and DS10). Its disc
  metadata reads CAV side 1, pictures 1–54000, user code 1066, Amendment 2
  present.
- The dry run verified all 12 captures against `sources.sha256` and found
  every start within three frames of the one noted by hand in the library.
- The video stacks all eleven mapped sets, DS2 DS3 DS5 DS11 DS12 DS4 DS6 DS1
  DS8 DS9 DS10 (decode-orc 2611e5b, 2026-10-26): DS2 is the compare report's
  suggested reference, and the rest follow by what each adds. Source
  Alignment reads three stamper groups (shared noise, not content), and the
  sets alone in theirs, DS3, DS5 and DS11, add the most. Against the f7f3094
  pack's five sets, black PSNR rises from 32.45 to 36.61 dB and the dropouts
  left fall from 775,353 to 420,088; white SNR falls from 31.58 to 30.62 dB,
  which decode-orc 1a152d6 traced to its measurement window (above): the
  5-set stack had DS4 first and the 11-set stack DS2. decode-orc reports
  that on that revision Source Alignment reads four stamper groups and white
  SNR is about 40 dB; neither is rebuilt here yet.
  Four 500-frame blocks fell back to equal weights where
  the noise model was not trusted, one of them the test card (1501-2000).
  Until then the video stacked DS4 DS12 DS2 DS1 DS8 only: that decode-orc
  read DS3, DS5 and DS11 as soft and the sharp sets as two pressings.
- The VFS stack is DS10, DS5, DS3 and DS11. 21 sectors that every sharp
  set's image holds with the same stride damage (decode-orc flags them bad)
  are read clean only by DS3, DS5 and DS11, the soft sets: the damage is on
  the sharp pressings. Two of the soft sets are needed for every sector the
  filesystem depends on to come from two captures, and DS10 backs up the
  rest; no three sets manage that. The hand-built image, stacked from sharp
  sets only, took the damaged bytes as good, so it differs from this one in
  those 21 sectors (`vfs.baseline_differs`).
- Rebuilt on decode-orc 1e62354 (decode-orc#354), 2026-10-30, scripts and
  projects only so far:
  - `map.orcprj` calibrates an FM Beat Cancel on every set (`<set> beat`).
    The carriers are committed as `framemaps/<set>.carrier`, beside where
    the side's picture ends (`framemaps/picture-band`).
  - `stack.orcprj` puts each set through its beat cancel before Align, sets
    `pressing_repair` (no `vbi_mono_average`: the side is stereo), sets
    Dropout Correction to `interpolate`, and adds `Band` (Picture Band
    Limit) before the sink.
  - The map stage fails a set whose picture numbers sit off its content.
  - Built 2026-11-01 on decode-orc ddae9e8 (merged to main as a7ec003):
    pack `fec2fe07b8db33e2`, every check passed. The video stage took
    198 min.
  - The other PAL sides' projects took the same chain on 2026-11-01:
    Community North, National A, both EcoDisc and both Countryside sides
    with `pressing_repair`, Volcanoes without it (one stamper group). Their
    packs rebuild on decode-orc main.

**Under way: EcoDisc**, one pack per side, each with its own decode script.

- **Side 1** (`discs/ecodisc-side1`, stem `ecodisc_s1`), from its five
  captures, one per set. `decode-ecodisc-side1.sh` is
  `decode-community-south.sh` with this side's set table. Its EFM data is
  localised, to about pictures 6000–8000, so the EFM check runs from picture
  6000. Its projects are Volcanoes', which also has five sets, DS1–DS5, with
  the names changed. There is no hand-built stack to compare with.
- **Side 2** (`discs/ecodisc-side2`, stem `ecodisc_s2`), from four captures:
  DS2 is the original single-sided pressing and has no second side. It is
  the first pack side with no EFM, so `decode-ecodisc-side2.sh` decodes with
  `--noEFM`, and its `disc.conf` says `DISC_EFM=no`. As planned above, that
  drops the EFM part of phase 2 and all of phase 6:
  - the set stage runs `set-quality.orcprj` only, and its `quality.json` has
    `efm: null`;
  - the compare stage runs no `vfs-stacker` and reports no VFS;
  - `selection.yaml` has no `vfs`;
  - the `vfs` stage reads "none";
  - the pack is `ecodisc_s2.mkv` alone, and its id is the hash of the mkv's
    line of SHA256SUMS;
  - the provenance has `vfs: null`, and the report leaves out the data-area
    section.

  build-pack.sh checks that `DISC_EFM` and the decode script's `--noEFM`
  agree. The side's frame count is checked against 35,501 pictures, since
  three of its four captures are misnamed `..._00001-54000`. It decodes with
  `transform3d` throughout, as the phase 5 table says.

**Under way: Countryside**, one pack per side, as for EcoDisc.

- **Side 1** (`discs/countryside-side1`, stem `countryside_s1`) and **Side 2**
  (`discs/countryside-side2`, stem `countryside_s2`), each from five
  captures, one per set: every set has both sides. The two decode scripts,
  `decode-countryside-side1.sh` and `decode-countryside-side2.sh`, are
  `decode-ecodisc-side1.sh` with each side's set table, and replace the
  two-sided `decode-countryside.sh`.
- Both sides carry EFM, localised to about pictures 9000–11000 on the first
  side and 9000–21000 on the second, so both packs have a VFS image and each
  EFM check runs from picture 9000. Each frame count is checked against the
  capture's file name: 54,085 pictures on the first side, 51,000 on the
  second.
- Their projects are EcoDisc Side 1's with the names changed. There is no
  hand-built stack to compare with.
- DS2's first side was captured with the player stalled on picture 52791 for
  2,984 frames, so its decode is 3,209 frames longer than the side. The decode check counts
  a long whole-side decode again without the frames that repeat the picture
  before, which the Disc Mapper drops.
- DS3 is soft on both sides (5-6 MHz response 0.09) and is left out of both
  videos. It stays in both VFS stacks: on Side 2 it alone recovered 14
  sectors the filesystem needs, which is why `vfs.accept: single-source`
  exists. They are seven pairs, EFM 42142–42251, all within `DATA1`.
- Both packs are built and pass their checks: Side 1 is bit-perfect (pack
  `4dbbdd206654fe8e`), Side 2 complete (pack `b9fb322187cfd621`). Both
  passed the hand check on the player on 2026-10-29.

**Complete: National A** (`discs/national-a`, stem `dd_national_a`).

- Thirteen captures: one per set, but DS1's, which is two passes. The player
  lost the disc at picture 37480, and the second pass picks up at 39001. The
  decode script `decode-national-a.sh` is `decode-community-south.sh` with
  this side's set table, and it lists the two passes as two sets, `DS1` and
  `DS1B`. National A has left `decode-domesday.sh`'s table, as Community
  South did.
- DS1B is decoded but left out of the map stage, so of both stacks. With it
  in, Source Alignment compared nothing: it compares the captures only over
  frames every source holds, and DS1 ends where DS1B begins. Its EFM image
  also puts data at sectors from 146, which a capture from picture 39001
  cannot hold, and vfs-stacker refused to stack it with the rest, which
  agree with each other everywhere. Eleven other sets hold its pictures to
  50852, and six all of them to 54000.
- DS3 reads no user code over the whole side (the others read 1986), and its
  lead-in is not seen; its EFM agrees with every other set's. The video
  stage expects the user code its sets agree on, and a set that read none
  no longer counts against it: a code not read is not a different one. Two
  sets reading different codes still leave it unknown, and stop the stage.
- The selection stacks all twelve mapped sets in both the video and the
  VFS. Most of each set's noise is its stamper group's (σ 13.5-14.2,
  against 3.9-7.1 of its own), so the stack gains by having all three
  groups; it is predicted at σ 8.15, against 14.04 for the best set alone.
- The EFM data runs from about picture 50 to 40900 (the hand-built image's
  good sectors run from 147 to 122676), so the EFM check runs from picture
  100.
- DS7 is in the table. On Community South ld-decode could not finish DS7's
  decode; on this side it finished and passed.
- Four decodes failed the frame count at first, which takes each capture's
  last picture from its file name. DS3's player held pictures for 557 frames
  (the longest #50831, for 359), so the check counts a long decode again
  without the held frames, as on Countryside. Three file names give the
  wrong end, so `LAST_PICTURE` in the decode script gives the measured one:
  DS9 ends at 51423 (named 53000), DS11 at 51587 (named 51000), and DS12 is
  whole to 52046, after which its player skipped about 78 pictures at a
  time to the end of the side.
- The baselines are the hand-built stack in `vp415e_projects/NationalA_output`
  (DS4, DS6, DS8 and DS10; CAV side 1, pictures 1–54000, user code 1986).
- `map.orcprj` and the set projects are Community South's with this side's
  sets; `selection.yaml` and `stack.orcprj` follow the compare report.
- Built 2026-10-29: pack `006f2bccc9d47698`. The video stack reads one run
  over pictures 1-54000 (the baseline has three), with no undecoded frames;
  its sample measures white SNR 39.49 dB, black PSNR 36.35 dB. The VFS image
  is bit-perfect (GOOD; no needed sector rests on one set) and holds the
  hand-built image's bytes in all 120241 sectors both recovered; its
  reference is in `pack.sha256`. It passed the hand check on the player on
  2026-10-29.

**Under way: Dragon's Lair** (`discs/dragons-lair`, stem `dragons_lair`),
an NTSC CAV film disc with 3:2 pulldown, from its five captures. It is not
a VP415e title: it is built as a video-only pack, as an NTSC reference for
decode-orc, the same way as EcoDisc side 2 (no EFM, no VFS stack).

- `disc.conf` gives `DISC_SYSTEM=NTSC`. build-pack.sh then expects an mkv of
  720×484 at 30000/1001, and `check-disc-metadata.py --system NTSC` checks
  the video block. The unnumbered frames are noted as pulldown, not as
  unexpected.
- The projects are NTSC (`NTSC_CVBS_Source`). The stack follows
  decode-orc#354's chain with these differences:
  - no FM Beat Cancel, which is PAL only;
  - no `vbi_mono_average`: the disc says mono but carries its sound on one
    carrier;
  - `pressing_repair` stays off: decode-orc#354 leaves it unmeasured on
    real NTSC.

  The sink decodes with `ntsc3d`.
- Built through compare on 2026-10-30. `selection.yaml` stacks DS3 DS1 DS2
  DS4 and drops DS5 (the faulty capture). The video stage failed its
  metadata check. decode-orc 1e62354's Dropout Correction marks VBI lines as
  dropouts and replaces them from other lines, which corrupts the picture
  numbers, so pictures drop out of the mkv's address map. It waits on the
  decode-orc fix, then reruns from the video stage, Weighted. The fix is
  decode-orc 9afae69c (branch 20261030-001, merged to main in #355, which
  flake.nix pins again). Weighted now marks only the active picture, Dropout Correction
  leaves lines outside it alone, and the sink's address map recognises a
  pulldown frame by its VBI. The video stage now also checks the mkv's
  address map against every video set alone (lib/check-address-map.py),
  which is what found it.

**Under way: Community North** (`discs/community-north`, stem
`dd_community_north`), from its 12 captures, one per Domesday set, each whole to
picture 54000 by its file name.

- `decode-community-north.sh` is `decode-national-a.sh` with this side's set
  table. Community North has left `decode-domesday.sh`'s table, which now
  holds National B alone.
- The EFM data runs from about picture 1950 to 44410: the hand-built image's
  good sectors are 5860-133242, besides a short run at 143-278, the same
  layout as Community South's on the other side of the disc. So the EFM
  check runs from picture 2000, as there.
- DS7 is left out of the table and the map, as on Community South. Its
  decode reached picture 54000 and then hung in the lead-out (field 108007;
  Community South's DS7 hangs at 108011), where it ran on a core for 20
  minutes without writing anything; it was stopped on 2026-10-29. National
  A's DS7 finished. The side is built from the other eleven sets.
- This is one of the two sides decode-orc's stacker study found pressed
  twice, so its compare report is the real test of phase 4's choice of
  pressing. The report finds one version. Wherever two EFM images both
  recovered a sector they hold the same bytes, but for sector 61788
  (GAZETTEER), which DS10 alone reads good with 861 bytes damaged. Every
  set's Disc Mapper reads the same identity, but DS2's, which reads no user
  code. Source Alignment's three stamper groups (A = DS1 DS4 DS5 DS8 DS9
  DS10 DS11, B = DS2 DS6 DS12, C = DS3) are shared noise, not content. Its
  noise model is not trusted, so the stacker weights every set equally.
- The selection stacks all eleven mapped sets in the video, DS6 first (the
  suggested reference). The VFS takes all but DS10, which is damaged (6.9%
  data loss after C2), supplies no sector, and is the one set that dissents
  anywhere.
- The baselines are the hand-built stack in
  `vp415e_projects/CommunityN_output` (DS2, DS4, DS6, DS8 and DS10). Its
  metadata reads CAV side 2, user code 1067, Amendment 2 present, pictures
  1-53999 in one run: it stops one picture short of the side.
- `map.orcprj` is Community South's eleven sets, and the set projects are
  Community South's, with the names changed. `selection.yaml` and `stack.orcprj`
  follow the compare report.
- Built 2026-10-30: pack `fb24c922f53ed3d1`. The video stack reads one run
  over pictures 1-54000, 18 of them undecoded (from 27117), which
  resolve by the arithmetic; its sample measures white SNR 39.1 dB, black
  PSNR 35.73 dB. The VFS image is bit-perfect (GOOD; no needed sector rests
  on one set) and recovers 62 sectors more than DS9 alone. It holds the
  hand-built image's bytes in all 127519 sectors both recovered but one,
  133242, in free space. That is the last sector of the hand-built image's
  sets, a part-filled tail, which this decode-orc's images end before; DS3
  alone runs past it and reads it blank. As on Community South (135117),
  the selection records it in `vfs.baseline_differs`. The reference is in
  `pack.sha256`.

**Complete: National B** (`discs/national-b`, stem `dd_national_b`), from
its 12 captures, one per Domesday set.

- The side is CLV, an hour of motion with no EFM. `decode-national-b.sh` is
  `decode-national-a.sh` with this side's set table, `--noEFM`, and its
  checks counted in timecode. ld-decode derives a picture number from the
  timecode, and the programme runs from 0:00:00.01 for 89924 frames.
  `disc.conf` gives `DISC_FORMAT=CLV`, `DISC_EFM=no` (as on EcoDisc side 2:
  no VFS stack, and the pack is the mkv alone), and `transform3d` on every
  frame. The sound is analogue stereo, though the VBI says mono.
- The spec starts a CLV programme at .00, but Domesday's starts at .01, as
  many CLV discs' may. `check-disc-metadata.py` now checks the programme's
  coverage on CLV as on CAV. A programme given from 0 is met by one that
  starts at .01, and the check notes it.
- ld-decode 6148260 hung on DS3 at 58:09, as on Community South's DS7. Its
  fix (63c24fd, "Drop a field whose sync stops partway") is in 1e8f04a,
  which flake.lock pins, and every set then decoded.
- Two captures run on past their programmes, so their frame count failed
  at first. `LAST_PICTURE` gives the measured last picture, and the check
  counts the frames to its first in-step read and notes the rest:
  - DS3 holds the programme to 87244 (58:09.19), then about 1680 frames of
    the player hunting around it.
  - DS7 reads in step to 65574 (43:42.24), then scans to 47:11 in steps of
    about 70 pictures.
- Expected two pressings, but the compare report finds one version. Every
  set reads CLV side 1, user code 1987, Amendment 2 present. Source
  Alignment's four stamper groups (A = DS1 DS2 DS7 DS10 DS12, B = DS3 DS9,
  C = DS4 DS5 DS6 DS8, D = DS11) are shared noise, not content. It predicts
  σ 5.65 for the Weighted stack, against 11.63 for the best set alone.
- The selection stacks eleven sets, DS6 first (the suggested reference), with
  `pressing_repair`. DS7 is dropped: the Disc Mapper places its scan frames
  as pictures up to output frame 70210, about 4600 of them among padding,
  and it adds little (σ 5.67 without it).
- The mkv's address map took two decode-orc fixes (decode-orc#356). The
  first frame of the programme is mixed: lead-in on one field, .01 on the
  other.
  - On a7ec003 the metadata writer gave that frame a run of its own, so two
    frames claimed .01. The hand-built stack has the same flaw.
  - 088bf80 made lead-in strict, which left picture 1 with no frame.
  - 2f60470 (#358) holds that a field carrying a number is the first field
    of its picture, as IEC 60856/60857 has it. In the Disc Mapper and the
    metadata, the mixed frame is now picture 1. When a picture repeats, the
    Disc Mapper keeps the copy with the lead field. DS10 had kept its
    repeat and sat a frame off from the other sets, so the suggested
    reference moved from DS10 to DS6.
- The baseline is the hand-built stack in `vp415e_projects/NationalB_output`
  (DS4, DS8, DS10 and DS6, Mean; 89926 frames, CLV side 1, user code 1987).
- Built 2026-11-03 on decode-orc 2f60470: pack `70245855795eba86`. The
  stack reads one run, from file frame 1 at .01, over pictures 1-89924,
  with no undecoded frames (the baseline has two runs and one undecoded).
  Its sample measures white SNR 39.08 dB, black PSNR 40.71 dB (in Mean
  38.55 and 40.24). The video stage took 408 min.

**Under way: City Culture 1** (`discs/city-culture1`, stem
`city_culture1`), from four captures: each of the library's two City sets
has one of each of the disc's two sides.

- The City Disc is four discs. Culture 1 is the one with two sides, and both
  carry the same content, so it is one pack built from the captures of both
  sides. A set is one capture, named for the disc set and the side (`DS1S2`
  is set DS1's second side). Culture 2 and the two Financial discs stay in
  `decode-city.sh` until each gets a pack.
- `decode-city-culture1.sh` is `decode-countryside-side1.sh` with this
  disc's set table. Its EFM data runs from about picture 36000 to the end,
  on both sides, so the EFM check runs from picture 36100. That was found
  with `efm_score` probes of DS1's two sides: every 1,000 file frames, then
  every 100 around the edge.
- Its projects are Countryside Side 1's, with four sets and the names
  changed. The stack is Volcanoes', since there is one stamper group:
  Weighted, without `pressing_repair`. The video sink decodes with
  `transform2d` throughout, as the phase 5 table has it. There is no
  hand-built stack to compare with.
- The compare evidence (orc-5323ee1, 2026-11-04): one version.
  - All four sets read CAV side 1, user code 1995, pictures 1-44003; the
    second side reads side 1 as the first does.
  - Source Alignment finds one stamper group, and no set is soft.
  - The predicted stack σ is 2.5, against 3.64 for the best single set.
  - The video stacks all four, DS1S1 DS1S2 DS2S2 DS2S1.
- The VFS took a decode-orc fix (decode-orc#359). The disc's EFM timecode
  jumps from 00:05:11 to 24:01:72, and its ADFS filesystem is addressed
  across the jump. On 2f60470 the EFM sink filled the gap on DS1S1 only
  (POOR, 1.9% loss). On the other three it packed the data after the jump
  about 107758 sectors early, so those images lined up with DS1S1's only
  before the jump, and the stack lacked 415 sectors in DATA. On 5323ee1
  every set fills the gap: the images are 132151-132157 sectors with
  offset == address, and every pair agrees wherever both recovered a sector.
- Built 2026-11-04 on decode-orc 5323ee1: pack `c092b29aa325fb6e`. The
  stack reads one run over pictures 1-44003, with no undecoded frames. Its
  sample measures white SNR 34.59 dB, black PSNR 33.25 dB (in Mean 34.51
  and 33.19). The VFS image is bit-perfect: GOOD, all 16 objects free of
  bad sectors, the 107902 bad sectors all before the filesystem (140) or in
  free space (107762); stacking gains 4 sectors over DS2S2 alone. Its hash
  is recorded in `discs/city-culture1/pack.sha256`. The video stage took
  60 min.

**Under way: City Culture 2** (`discs/city-culture2`, stem
`city_culture2`), from two captures, one in each of the library's two City
sets. The disc is single-sided.

- `decode-city-culture2.sh` is `decode-city-culture1.sh` with this disc's
  set table, and Culture 2 leaves `decode-city.sh`. DS1's start target
  stays picture 4, as it was there. Its EFM data runs from about picture
  31000 to the end on both captures, so the EFM check runs from picture
  31100. That was found with `efm_score` probes of both: every 1,000 file
  frames, then every 100 around the edge.
- Its projects are Culture 1's, with two sets.
- The compare evidence (orc-5323ee1, 2026-11-04): one version.
  - Both sets read CAV **side 2**, user code 1996, pictures 1-39104,
    though the library names the captures `Side1`. `DISC_SIDE` is 2.
  - Source Alignment finds one stamper group. The predicted stack σ is
    4.73, against 6.68 for either set alone.
  - The video stacks DS2 DS1, the report's order. The VFS stacks DS1 DS2.
- The VFS is GOOD and whole, but not bit-perfect. Of the sectors the
  filesystem needs, 102 were recovered by one set alone (68 by DS1, 34 by
  DS2), and with two captures there is no third to back them. The two sets
  agree wherever both recovered a sector. `vfs.accept: single-source`
  accepts that, as on Countryside Side 2.
- Built 2026-11-04 on decode-orc 5323ee1: pack `b7d5f2b12ce0882d`. The
  stack reads one run over pictures 1-39104. 14 frames are undecoded
  (numbered on the disc, not recovered), and every picture still
  resolves. Its sample measures white SNR 33.82 dB, black PSNR 32.67 dB
  (in Mean 33.82 and 32.68). The VFS image has 92902 bad sectors, all
  before the filesystem (140) or in free space (92762). Its hash is
  recorded in `discs/city-culture2/pack.sha256`. The video stage took
  28 min.

**Under way: City Financial 1** (`discs/city-financial1`, stem
`city_financial1`), from one capture, set DS2's: set DS1 was missing the
disc when it was captured. The disc is single-sided. It is the first pack
built from one set.

- `decode-city-financial1.sh` is `decode-city-culture2.sh` with this disc's
  set table, and Financial 1 leaves `decode-city.sh`. Its EFM data lies in a
  band, from about picture 29700 to about 36000, not to the end of the
  side, so the EFM check runs over pictures 29800-35900. That was found
  with `efm_score` probes: every 1,000 file frames, then every 100 around
  each edge.
- Its projects are Culture 2's with one set. The map keeps Source Align so
  the map stage reads it as every other; with one source it measures no
  stamper groups and no picture band, so the stack's Picture Band Limit
  keeps its 5.4 MHz default. The stack drops `pressing_repair`, having no
  other stamper group to repair from; the Stacker gains only from repeats
  of held pictures (`still_frame_stacking`).
- A one-set pack took a vfs-verifier change (Domesday86/vfs-verifier#1):
  vfs-stacker wanted two or more images. From 1e0d35b it takes one, and
  pads, checks and gives a RESULT as usual.
- The compare evidence (orc-5323ee1, 2026-11-05): DS2 reads CAV side 1,
  user code 1993, pictures 1-53981. `DISC_SIDE` is 1.
- The VFS is GOOD and whole, but not bit-perfect: all 7176 sectors the
  filesystem needs rest on DS2 alone. `vfs.accept: single-source` accepts
  that. The capture's image reaches 108141 sectors, and the stack pads it
  to the 162114 its filesystem ("Cityfin") describes.
- Built 2026-11-05 on decode-orc 5323ee1 and vfs-verifier 1e0d35b: pack
  `61b9ed6ab9392037`. The stack reads one run over pictures 1-53981. 12
  frames are undecoded (numbered on the disc, not recovered), and every
  picture still resolves. Its sample measures white SNR 32.87 dB, black
  PSNR 30.23 dB (in Mean the same). The VFS image has 142977 bad sectors,
  all before the filesystem (141) or in free space (142836, 53973 of them
  padding); all 29 objects are free of bad sectors. Its hash is recorded
  in `discs/city-financial1/pack.sha256`. The video stage took 27 min.

**Under way: City Financial 2** (`discs/city-financial2`, stem
`city_financial2`), from two captures, one in each of the library's two City
sets. The disc is single-sided. It is the last City disc, so
`decode-city.sh`, which decoded the discs that had no pack yet, is gone.

- `decode-city-financial2.sh` is `decode-city-culture2.sh` with this disc's
  set table. Its EFM data lies in two bands, about pictures 30800-33000 and
  from about 49000 to the end of the side, so the EFM check runs over a list
  of ranges, `EFM_PICTURES`, 30900-32900 and 49200-52200. That was found
  with `efm_score` probes of both captures: every 2,000 file frames, then
  every 100 or 200 around each edge.
- DS2's capture reads in step only to picture 43872, though its name says
  44611. From there the player sticks and hunts for about 1900 frames, then
  scans on and holds 44611. `LAST_PICTURE` gives 43872, as on National B,
  so the frame count check counts to it and notes the 1990 frames after.
  DS2's first decode failed that check and was adopted once
  `LAST_PICTURE` was in.
- Its projects are Culture 2's, with DS1 first in the stack, the report's
  suggested reference.
- The compare evidence (orc-5323ee1, 2026-11-05): one version.
  - Both sets read CAV **side 2**, user code 1994, though the library names
    the captures `Side1`. `DISC_SIDE` is 2. DS1 reads pictures 1-52522, the
    whole side, though its name says 52523; `DISC_PICTURES` is 1-52522.
  - Source Alignment finds one stamper group. The predicted stack σ is
    11.04, against 15.62 for either set alone.
  - The video stacks DS1 DS2, and so does the VFS.
- The Disc Mapper misplaces 9 of DS2's frames (decode-orc#364). At the end
  of DS2's hunting the player jumps from picture 44217 to 44514 and scans on
  to 44805. The Mapper takes the jump for a corrupted number and maps the
  frames after it 296 pictures early, at 44218-44509, so the stack mixes
  each with DS1's true picture there and those 9 frames come out
  undecoded. The pack is built without waiting for a fix.
- Neither capture reaches the lead-out, and the metadata check wanted one.
  `disc.conf` now says `DISC_LEAD_OUT=absent`, which build-pack.sh reads:
  the check then wants the lead-in marked and no lead-out, and notes why.
  It is done in build-pack.sh, not in `lib/check-disc-metadata.py`, which
  is a stamp input of every video stage. A side that says nothing is
  checked as before, and its stamp is unchanged.
- The VFS is GOOD and whole, but not bit-perfect: 465 of the sectors the
  filesystem ("Cityfin2") needs rest on DS1 alone: DS2 never reaches the
  second band, and adds 1 sector.
  `vfs.accept: single-source` accepts that.
- Built 2026-11-05 on decode-orc 5323ee1 and vfs-verifier 1e0d35b: pack
  `5cedc01c7bedb103`. The stack reads one run over pictures 1-52522. 9
  frames are undecoded, those of decode-orc#364, and every picture still
  resolves. Its sample measures white SNR 35.90 dB, black PSNR 33.63 dB (in
  Mean the same). The VFS image has 140423 bad sectors, all before the
  filesystem (141) or in free space (140282); all 29 objects are free of
  bad sectors. Its hash is recorded in `discs/city-financial2/pack.sha256`.
  The video stage took 36 min.
- Rebuilt 2026-11-05 on decode-orc 7995d1f (palstill, Channel Equalise):
  the video stage fails, and the 5323ee1 pack stays the current one. The
  frame maps are unchanged, and Channel Calibration reads a smear of 0.096
  with a time constant of 4.83 samples. Since decode-orc#361 the two-input
  Weighted stack averages where the inputs disagree rather than marking
  dropout. At three frames of DS2's hunting, 43844, 43911 and 43968, both
  inputs read the right picture, but the stacked frame decodes as another
  valid one (47358, 50440, 21030). One of the #364 frames, 44317, which was
  undecoded, now reads 26108. So 4 addresses are claimed twice and 4
  pictures resolve to no frame (decode-orc#365).
- Rebuilt 2026-11-05 on decode-orc 30d9506 (#366, which closes #364 and
  #365): pack `e8bebfb676cff5b6`, now the current pack. #365 is fixed: no
  address is claimed twice and every picture 1-52522 resolves. #364 is
  not: the frame maps are byte for byte those of 5323ee1, and the same 9
  frames (44218-44509) are undecoded. In capture order DS2 reads 44217 at
  frame 45777, 44514 at 45778, then 44805 at 45780, and only then scans
  back to 44611 at 45802. The second jump, 291 pictures in 2 frames, is
  what the fix's test case lacks, so the run after it is still placed 296
  pictures early. The sample measures white SNR 35.90 dB, black PSNR
  33.63 dB, as before; the VFS image is unchanged. The video stage took
  47 min.

**Under way: North Polar** (`discs/north-polar`, stem `north_polar`), from
its two captures, of two copies of the disc. It is single-sided, not a BBC
title, and carries no EFM, so it is built as EcoDisc side 2 is: the mkv
alone.

- `decode-north-polar.sh` was the last script from before the per-pack
  framework: it had no stamp, no `--adopt` and no `DECODE_FLAGS`, and offered
  `--efm`. It is now `decode-ecodisc-side2.sh` with this disc's set table,
  `--noEFM` asserted, and the frame count check of EcoDisc side 1, which
  counts to the last picture the capture's file name gives.
- Neither capture reaches the lead-out. DS2's runs to picture 54348, past
  the 54000 a CAV side usually holds; DS1's stops on 51438, while the disc
  goes on (probes of both captures' ends, 2026-11-05). So `disc.conf` says
  `DISC_PICTURES=1-54348` and `DISC_LEAD_OUT=absent`, and DS2 alone covers
  the last 2910 pictures.
- The Disc Mapper, run on 20-frame probe decodes, reads CAV side 1, 12 inch,
  Amendment 2 present, sound mode bilingual, on both captures; `DISC_SIDE`
  is 1.
- Its projects are City Financial 2's, which also has DS1 and DS2, with the
  names changed and the video sink on `transform3d` throughout, as the
  phase 5 table says. The stack keeps Channel Equalise: the guide measures
  the Domesday sides, not this disc, so the calibration decides, and
  passes every frame unchanged if it finds no smear. `pressing_repair` is
  off until the compare report says whether the two copies are of different
  stamper groups. `selection.yaml` follows the compare report. There is no
  hand-built stack to compare with.

**Under way: Apple Visual Almanac** (`discs/apple-almanac-side-a` and
`discs/apple-almanac-side-b`, stems `apple_almanac_side_a` and
`apple_almanac_side_b`), each side from its three captures, of three copies
of the disc. Like Dragon's Lair it is NTSC and not a VP415e title, and it
carries no EFM, so each side is built as a video-only pack, the mkv alone.

- Each side has its own decode script and `discs/` folder (one script per
  pack). Their projects are Dragon's Lair's, cut to DS1-DS3: no FM Beat
  Cancel or Channel Equalise (both PAL only), no Audio Channel Map, and
  `pressing_repair` off, as decode-orc#354 leaves it unmeasured on real
  NTSC. The stack lists the sets in set order until `selection.yaml` gives
  its order.
- The disc is stills, video and film in 3:2 pulldown, and which pictures are
  which isn't known yet. So the sink decodes with `ntsc2d, held:ntsc3d`, as
  the City discs took `palstill, held:transform3d` until their ranges were
  given.
- The Disc Mapper, run on DS1 of each side (2026-11-05), reads side A as CAV
  side 1, user code 1315, and side B as CAV side 2, user code 2315, both
  Amendment 2 present, CX off, sound mode bilingual, with the lead-in and
  lead-out seen. So `DISC_SIDE` is 1 and 2, `DISC_PICTURES` 1-50683 and
  1-53361, and `DISC_LEAD_OUT` is left at `seen`. It keeps 3318 pulldown
  frames on side A and 640 on side B.
- The six decodes on the share are from ld-decode 6148260, so the decode
  stage will decode them again on 1e8f04a. `selection.yaml` follows the
  compare report. There is no hand-built stack to compare with.

## Decisions

| Question | Decision |
| --- | --- |
| Display aspect | The analogue active line at 4:3: `display_aspect_ratio` `auto`, sample aspect 128:117 (PAL) or 1936:2133 (NTSC), since decode-orc 6e8e467; 4:3 over the whole frame before |
| Chroma decoder | Per side (phase 5 table): `transform3d` on every frame for Domesday National B, EcoDisc side 2 and North Polar; by known picture ranges (`transform3d` on the motion, `palstill` on the stills) for Volcanoes, EcoDisc side 1, both Countryside sides, National A and Community North and South; by frame ranges for the four City discs (given as source frames and put on the sink's frames through each side's frame map); on NTSC, `ntsc3d` for Dragon's Lair and `ntsc2d, held:ntsc3d` for both Apple Visual Almanac sides |
| Library access | Read-only, never written; all output and r/w goes to the decodes share |
| Choosing sets and removing outliers | Decided by a person from the phase 4 results, then committed; the scripts are not dynamic |
| Outputs per title | One emulation output per AIV title (one stem per side); outlier sets are dropped, never made into a second output |
| Choosing a pressing | The content version (disc identity, vfs-stacker's systematic dissent) with the most available sources; sets of other versions are dropped. Source Alignment's stamper groups are shared noise, not versions, and a set alone in one is kept (since 2026-10-26) |
| Project files | Committed per disc side, built for its selected sets |
| Decode scripts | One per pack (disc side), which lists that side's captures and stamps its decodes; `decode-domesday.sh`, which held the Domesday sides without one, was removed once National B got its own |
| Final pack check | Outside the build since 2026-11-01: the pack stage's own checks are the last; `install-pack.sh` puts a pack on the player |
| Old outputs | Keep the current version and the previous one only |
| Linux mounts | No fstab or automount snippet in the repo; the script prints the mount command if a share is missing |
