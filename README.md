# F3Forever Nightly

Experimental builds of [F3Forever](https://github.com/LootJunkieAzza/F3Forever)'s `main`
branch, made automatically once a day when `main` has changed and its automatic tests
passed. This repository holds no code: only this README and the nightly releases.

**Nightlies are experimental.** They are checked only by the automatic tests, not by a
release's play-testing, and may crash or break saves. For a normal game use the
[stable releases](https://github.com/LootJunkieAzza/F3Forever/releases).

- Each release is named by its build: `nightly-YYYYMMDD.N` (the UTC date, then the day's
  number). The newest seven are kept; older ones are deleted.
- Each release lists the changes since the previous nightly and since the last stable
  release. These are not release notes.
- The archives hold the same programs as a stable release (game, launcher, viewer,
  fnvtool) for Windows and Linux, with `SHA256SUMS.txt`. **No game content**: you need
  your own copy of Fallout 3.
- Unpack a nightly into its own folder, not over a stable install.

## Reporting a problem

Open an issue in the [main repository](https://github.com/LootJunkieAzza/F3Forever/issues)
and say which nightly you ran (the pause menu's version line shows it). Issues are not
taken here.

How the channel works: [docs/design/nightly-channel.md](https://github.com/LootJunkieAzza/F3Forever/blob/main/docs/design/nightly-channel.md).
F3Forever is licensed GPL-3.0-or-later; see the main repository.
