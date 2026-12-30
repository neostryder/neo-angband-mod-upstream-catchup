# Changelog

All notable changes to this mod are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow the
mod's own `manifest.json`, which is what the game reads, and each released
version has a matching git tag that an install pins itself to.

An entry has to matter to somebody running the mod. Documentation wording,
internal refactoring and test-only additions are not recorded here.

Every entry cites the upstream Angband commit it carries, because that citation
is what decides membership: a change with an accepted upstream commit belongs
here, and one without belongs to the `bug-fixes` mod.

Starting with this entry, an entry opens with one or more bracketed tags.
`[Visible]` marks a change a player would notice in the game or mod itself;
`[Internal]` marks one that touches only code, tooling, or a maintainer's own
workflow, with nothing for a player to see. A further tag (`[Security]`,
`[Balance]`, `[UI]`, `[Modding-API]`, `[Localization]`, `[Save-Compat]`,
`[Docs]`, `[Content]`, `[Compatibility]`, and others as they come up) names
what kind of change it is. Lists appear in this order and each is omitted
when empty for a release: Added, Changed, Removed, Fixed. Earlier entries
were not retagged.

## [Unreleased]

## 1.3.0-beta.3 - 2026-12-29

### Added

- [Visible] [Balance] **Death molds can use the corrected hearing range.** The new setting Post-4.2.6 death mold hearing gives death molds a hearing range of 2 instead of 200, as upstream corrected after 4.2.6. It is off by default (upstream commit 5da31305a).

### Changed

- [Visible] [Compatibility] The mod now requires Neo Angband 1.23.0-beta.6 or later.
- [Visible] [UI] **The upstream wording setting carries more corrections.** Trap descriptions name the stat each dart trap drains, the Home has a rewritten description, "can not" becomes "cannot" in descriptions, messages, symbol help, and equipment comparisons, and the disarm command's label mentions locking doors. The disarm label needs a game build with the command menu registry, and the other corrections work as before (upstream commit 73c851ab4, c6e499b5a, and 43ae88cd9).

## 1.3.0-beta.2 - 2026-10-30

### Changed

- [Visible] [Compatibility] **Upstream Catch-up now needs Neo Angband 1.23.0-beta.1 or later.** The earlier 1.22.0 floor named a game that offers only mod API 1, so a player on it could be offered this mod and fail to load it.

## 1.3.0-beta.1 - 2026-10-30

### Changed

- [Visible] [Modding-API] **Runs on mod API 2 and needs engine 1.22.0 or newer.** The tile, projection, and restored-level rules are declarations the game applies itself, so the mod now asks for three permissions (tiles, projections, monster tracking) that you grant once on the Mods screen. Every rule does what it did before.

### Removed

- [Internal] **Removed this repo's own Discord release announcer.** Its workflow, script and test are gone. The releases site at releases.rpgm.tools now posts each new release to the Neo Angband announcements forum.

## 1.2.0 - 2026-09-26

### Added

- [Visible] [Content] **Post-4.2.6 text corrections now covers item descriptions too.** An "Affects your" line ends with a full stop, an effect you must aim says "It requires a target.", and wands, staffs, rods and activated items say "When used" (upstream ad5c8401a and 4153ff6a6). The game itself now shows 4.2.6's wording here, so this section brings back the wording you saw before. It needs a recent engine release.
- [Visible] [Content] **Post-4.2.6 text corrections carries two more upstream corrections.** Vampire Strike says exactly how many hitpoints it drains, and the Priest spell Light of Manwë becomes Light of Varda, with the blessed property blessed by the Valar; the last two used to ship in Bug Fixes. The README cites each upstream commit.

### Changed

- [Visible] [UI] **Setting descriptions read more plainly.** The rule and section descriptions in the mod manager are rewritten for clarity.
- [Visible] [Docs] **The README explains in plainer words why every toggle starts off and how each upstream commit after 4.2.6 was checked.** The terms and AI usage policy are reworded too.
- [Visible] [Compatibility] **Needs Neo Angband 1.18.0 or newer.** The new item-description corrections rely on text hooks that game version added, so an older game is offered Upstream Catchup 1.1.0 instead.

### Fixed

- [Visible] [UI] **The Post-4.2.6 text corrections description shows the name Ossë correctly.** It displayed a garbled "OssÃ«".

## 1.1.0 - 2026-09-11

### Fixed

- [Visible] [Modding-API] **Toggling "Post-4.2.6 tile assignments" mid-run now correctly prompts a reload instead of silently doing nothing** (neostryder/neo-angband#186).

## 1.0.0 - 2026-08-26

### Changed

- `manifest.json`'s version and engine floor move to 1.0.0, matching the
  host game's own public release.

## 0.1.3 - 2026-08-24

### Added

- **Post-4.2.6 shapechange flag learning (`catchup.shapeFlags`, off by
  default).** A shape's obvious flags are now learned directly, instead of
  only through whatever you have worn, matching upstream commit
  [`c8036c515`](https://github.com/angband/angband/commit/c8036c51537942a560e3d7f81749c431bbb4701f)
  (2026-07-21), raised in the comments on FAangband issue
  [#465](https://github.com/NickMcConnell/FAangband/issues/465). Without it, a
  fox shapechange grants Free Action and nothing worn needs to carry it - but
  the game never told you, because `shape_learn_on_assume` only ever checked
  your equipment. This teaches exactly the same obvious flags the shape
  already reveals on assuming it; it does not reveal a resistance or anything
  else about the shape you would still have to experience in play to learn.
  Needs the engine release that added the `shapeLearnObviousFlagsDirectly`
  seam; on an older engine the rule is inert and the rest of the mod is
  unaffected.
- **Post-4.2.6 restored-level tracking (`catchup.levelRevisitTracking`, off by
  default).** On return to a persistent level or after single combat, discard
  the former player-noise field and age the old scent trail for the world ticks
  spent away. This matches upstream commit
  [`5c45eb958`](https://github.com/angband/angband/commit/5c45eb9588b8227d4f1b1998e0a627ad7ee11a75)
  (2026-08-18), the level-revisit half of the noise portion of upstream issue
  [#4605](https://github.com/angband/angband/issues/4605). It is intentionally
  separate from `bug-fixes`' heatmap save/reload preservation: the two handle
  different lifecycle events and make opposite choices for the old fields.

## 0.1.2 - 2026-08-24

### Added

- **Post-4.2.6 projection corrections (`catchup.projections`, off by default).**
  A blast radius larger than the game's maximum projection range is now held at
  that maximum, matching upstream commit
  [`f0f6bd223`](https://github.com/angband/angband/commit/f0f6bd223b6b9faf0072b0ae7ffb34a812b97349)
  (2026-07-28), which closed upstream issue
  [#6671](https://github.com/angband/angband/issues/6671). Without it a blast
  reaches distances its own damage table has no entry for, and every grid out
  there receives damage that is not a number at all. A radius already within
  range is left exactly as it was, so switching the rule on changes nothing any
  4.2.6 spell, breath, wand or trap can ask for - only another mod, or the debug
  command, reaches the case this covers. This is the mod's first rule that
  changes engine behaviour rather than content, and it needs the engine release
  that added the projection-radius seam; on an older engine the rule is inert
  and the rest of the mod is unaffected.

## 0.1.1 - 2026-08-24

### Added

- **Post-4.2.6 text corrections (`catchup.text`, off by default).** The
  Trident 'of Wrath' description now spells the Maia's name "Ossë" instead
  of 4.2.6's "Osse", matching upstream commit
  [`f1b1626f6`](https://github.com/angband/angband/commit/f1b1626f6)
  (2026-07-26). This shipped briefly in `neo-angband-mod-bug-fixes` 0.19.0
  and was retracted there in 0.19.1: an accepted upstream commit belongs
  here, not in `bug-fixes`.

## 0.1.0 - 2026-08-24

First release.

### Added

- **Post-4.2.6 tile assignments (`catchup.tiles`, off by default).** Four
  upstream commits that give a creature or an item a picture in a tile set that
  was leaving it as a coloured letter. The art was already in the sheet in every
  case; only the line pointing at it was missing.
  - [`7e8b58325`](https://github.com/angband/angband/commit/7e8b58325) - Beorn's
    bear form in David Gervais' tiles, resolving upstream issue
    [#4848](https://github.com/angband/angband/issues/4848).
  - [`2e9703d42`](https://github.com/angband/angband/commit/2e9703d42) - the
    Knight's Shield in Shockbolt Dark and Light, related to upstream issue
    [#6542](https://github.com/angband/angband/issues/6542).
  - [`9b04b692d`](https://github.com/angband/angband/commit/9b04b692d) - the Sip
    of Miruvor and the Draught of the Ents in Nomad's tiles.
  - [`655812a54`](https://github.com/angband/angband/commit/655812a54) - eight
    assignments in Adam Bolt's tiles, for art the sheet already carried and
    nothing pointed at.

  Each block applies to the tile set upstream wrote it for and to no other, and
  only where that set assigns nothing already, so no picture anybody drew is
  replaced. Nothing here changes a rule, a die roll or a level, and none of it is
  visible in ASCII.

- **A fifth commit in the same range needs no port and is recorded as such.**
  [`ab2d65386`](https://github.com/angband/angband/commit/ab2d65386) deletes two
  stale comment lines from the Shockbolt pref files and changes no assignment.
  It is named in the README's table rather than stubbed, because a stub would be
  a row claiming work that does not exist.
