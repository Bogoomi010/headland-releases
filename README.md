<div align="center">

**English** | [한국어](docs/README_ko.md)

<img src="app-icon.png" width="96" alt="Headland" />

# Headland

### Your git repository, drawn as a map of islands

[![Release](https://img.shields.io/github/v/release/Bogoomi010/headland-releases?style=flat-square&color=8b5cf6)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../releases/latest)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=flat-square&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Bogoomi010)

**[Download](../../releases/latest) | [Issues](../../issues) | [Sponsor](https://github.com/sponsors/Bogoomi010)**

<br />

<img src="docs/assets/sea-day.png" width="920" alt="Headland island map: a tilted view of a sea where each branch is an island with its own village, the current branch has a gold rim and a lighthouse on HEAD" />

</div>

Headland is a git client for Windows. Every branch is an island and every commit is a tile, so you see at a glance which branches exist, where they forked, what has been merged and what you have not pushed yet.

## What's on the map

| On the sea | In git |
|---|---|
| **Island** | A branch. Every tile is a commit |
| **Gold rim and lighthouse** | The current branch and HEAD |
| **Dashed sand tile** | A commit you have not pushed |
| **Fog** | Commits that exist only on the remote |
| **Yellow flag** | Another branch pointing at that tile |
| **Cargo ship** | A merge or a push |
| **Mail plane** | A fetch or a pull |

<div align="center">
<img src="docs/assets/sea.gif" width="880" alt="The island map in motion: sailboats crossing merge lines, surf around the islands, a turning lighthouse beam and a kraken surfacing and sinking" />
</div>

- Scroll to zoom, drag with the middle button to pan, hover a tile to see its commit.
- Drag an island onto another branch to merge it. Double-click an island to check it out.
- Right-click for checkout, merge, rebase, tag, revert, cherry-pick and more.
- `Ctrl+F` finds commits by message, author, hash, file or code, on the map as well as in the classic history.

## Three ways to look

| | |
|---|---|
| **Island map** (default) | The cartoon sea above. |
| **Simple islands** | The same map as flat tiles with the standard look, for a quiet screen at work. Turn on **Simple islands** in ⚙ Settings. |
| **Classic history** | The commit graph you already know. Turn on **Classic history** in ⚙ Settings. |

All three share the same buttons for changes, commit, pull, push and stash.

## Safe

- Discard, delete, reset and rebase show the exact command before they run. No force push, no `reset --hard`.
- Headland uses the git and credentials already on your PC. Passwords go straight to git and are not saved.
- Updates download in the background, and every update is signed.

## Install

Windows 10 or later, 64-bit, with git on your `PATH`.

1. Download `Headland_x.y.z_x64-setup.exe` from the [latest release](../../releases/latest).
2. Run it. It installs into your user folder, no administrator prompt.

The installer is not code signed yet. If SmartScreen stops it, choose **More info**, then **Run anyway**. The app speaks English, 한국어, 日本語 and 中文.

## Supporting Headland

Headland is free, with no paid version. If you'd like to say thanks, you can on [GitHub Sponsors](https://github.com/sponsors/Bogoomi010). It unlocks nothing, and not supporting is completely fine.

## License

[GPL-3.0-only](LICENSE). The source code is at [Bogoomi010/headland](https://github.com/Bogoomi010/headland). The license covers the code, not the name Headland or its logo: a modified version needs its own name and logo ([TRADEMARK.md](https://github.com/Bogoomi010/headland/blob/main/TRADEMARK.md)). Open source components inside keep their own licenses (`THIRD-PARTY-NOTICES.txt` in the install folder).

<sub>Screenshots and recordings: an earlier Headland interface on Windows 11, with a demo repository.</sub>
