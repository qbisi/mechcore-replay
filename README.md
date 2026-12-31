# mechcore-replay

Collected Mechabellum match documents for
[mechcore](https://github.com/qbisi/mechcore):

```
matches/<version>/<BattleID>-rN.yaml
tournaments/<date>-<region>/<BattleID>.yaml
```

`<version>` is the game's `Application.version`, as pinned by mechcore's
`packs/mechabellum/pack.yaml`. `BattleID` comes from the native battle record and `N` is the
last captured spectator round, which can lag the lobby's displayed round.

`matches/` holds spectator captures partitioned by game version. `tournaments/`
holds server-downloaded tournament matches, grouped by the date printed by
`tournament-replays.py list` (`YYYY-MM-DD`) and region (`asia`, `europe` or
`americas`). Dates use the collector's timezone unless explicitly selected
with `--timezone`; use the same timezone when collecting an event again.
Tournament filenames retain the native `BattleID` without a captured-round
suffix. Match headers record the game version in `build`.

A document can hold a complete prefix or start at an available `state(N)`.
It contains only the captured contiguous rounds and their recorded decisions;
missing opening choices and earlier rounds are not invented. One file does
not imply a complete match or a final settlement.

Files are generated from locally recorded or server-downloaded native GRBRs by
`mechcore convert --to match`. The collector leaves the room before converting
and publishes `BattleID-rN.yaml` atomically. Tournament collection uses
`tournament-replays.py download --id <ID> --publish`; existing local collections
can be uploaded with `tournament-replays.py publish --source <directory>`.
Only generated match YAML is uploaded. Native inputs, download manifests and
tournament metadata stay local. Documents are never hand-edited.
See mechcore's [corpus tools](https://github.com/qbisi/mechcore/blob/master/scripts/corpus/README.md)
for collection, conversion and publication commands.

**Ordinary publication is append-only.** New match files are
added without rewriting, renaming or removing existing ones. An existing name
must contain identical bytes. The one-time migration removed the native GRBR
files from the current tree and replaced them with collected match documents;
the earlier native archive remains available in Git history. New GRBR files
are not published here.

The separately authorized, one-time action-normalization refresh regenerated
the 2026-10-24 Saturday tournaments in place: Asia under `2026-10-24-asia`,
Europe under `2026-10-25-europe`, and Americas under `2026-10-25-americas`.
It replaced 734 generated matches and added the previously unconvertible
`20261025--436` match. This exception does not change ordinary publication.

The separately authorized, one-time supply-deposit and match-header migration
regenerated every existing tournament document through the previous GRBR
writer, the supply-deposit converter and the current canonical writer. Migrated
headers state `source: game` and `rules: {reinforcements: true, full_tech_loadout: false}`, retaining each
player's recorded technology choices. Rapid Resupply decisions use the inverse
Deposit Supply convention, with the corresponding supply checkpoints. Opening
Elo labels and final results are retained from the collected documents because
native GRBR does not carry those labels. This exception does not change
ordinary append-only publication.

A subsequent one-time migration restored native Rapid Resupply and regenerated
all 2,562 tournament matches for the current match schema. The migration
decoded the inverse deposit convention through the previous GRBR writer
and converted with mechcore master at commit `6a2088c1`. The original match
headers, opening decisions and result segments were retained, including
Elo labels and recorded technology loadouts. The standard append-only rule
continues to govern ordinary publication.

A subsequent one-time migration repaired 319 tournament matches (440 round-sides)
whose earlier pre-`ecece355` action normalization had retargeted an
`intensive_training` release onto a `field_recovery`-recovered unit instead of
the formation upgraded without a full experience bar. Each affected release was
restored to its upgraded formation and formatted with mechcore master at
`af2f23c6` (enforcing the full-bar upgrade check from `bb7262c8`), retaining all
headers, states, Elo labels, loadouts and final results. The standard
append-only rule continues to govern ordinary publication.

A subsequent one-time migration removed redundant `reinforce_choice: -1` entries
from round-opening state segments across all 2,562 tournament matches to match
the opening-state schema introduced in mechcore commit `6b855286`. All headers,
actions, other state fields and final results were retained unchanged. The
standard append-only rule continues to govern ordinary publication.

A subsequent one-time migration converted 17,713 `reinforce_offers` blocks
across all 2,562 tournament matches into structured offer entries
(`{type, name, cost}`, plus `{unit, level, squads}` for unit cards) to match
the structured-offer schema introduced in mechcore commit `c978d297`. All
headers, actions, other state fields and final results were retained unchanged.

A subsequent one-time migration moved 31,372 fitted equipment entries back onto
their units' `equipments` lists, renamed side `equipment` to `equipments` for
4,755 unfitted stock items across 2,096 affected tournament matches, and
standardized document tower indices (`0 = energy_tower`, `1 = research_center`)
across 40,550 `state` blocks and 988 red `strengthen_tower` actions (canonically
re-sorting 87 dual-strengthen rounds; all 2,562 verified canonical) to match
mechcore commits `e01c89dc` and `123d1b90`. All headers, actions, other state
fields and final results were retained unchanged. The standard append-only rule
continues to govern ordinary publication.

A subsequent one-time migration updated all 2,562 tournament matches for the
match header and round-0 state schema refactor: replacing header `rules` with
top-level `reinforce`, `max_round` (derived from `map_id`), and `base_core`
(derived from `map_id`); encoding each side's `tech_loadout` in compact positive
42-character Base64url bitset form (with full catalogs written as `full`) so
header sides fold onto single flow lines; and moving opening `offers` (with
explicit `core_modify`) and initial `constructions` into a `kind: state,
round: 0` segment ahead of round 0's actions. All round 1+ states, actions, Elo
labels, player seeds, and final results were retained unchanged, and all 2,562
documents match canonical `mechcore format`. The standard append-only rule
continues to govern ordinary publication.

A subsequent one-time migration updated all 2,562 tournament matches to move
`base_core` and each side's `seed` out of the `kind: match` header and into
`state(0)` (`kind: state, round: 0`) as per-side `reactor_core` and `seed`. All
round 1+ states, actions, Elo labels, technology loadouts, and final results
were retained unchanged, and all 2,562 documents match canonical `mechcore format`.
The standard append-only rule continues to govern ordinary publication.

A subsequent one-time migration decoded all 5,124 legacy 42-character Base64url
`tech_loadout` bitsets across the 2,562 tournament matches (against their
recorded `2.0.0.5.2340` technology table) into explicit `{unit: [tech, ...]}`
mappings to match mechcore commit `a229698d`, which removed positional Base64url
loadout encoding. All non-loadout header metadata, states, actions, Elo labels,
and final results were retained byte-identical, and all 2,562 documents pass
`mechcore upgrade`. The standard append-only rule continues to govern ordinary
publication.

A subsequent separately authorized, one-time migration anonymized player names
across all 2,562 `2.0.0.5.2340` tournament matches (5,124 sides), replacing
`blue.name` and `red.name` in match headers with `blue` and `red` via mechcore's
corpus anonymizer. All other header metadata (build, Elo labels, technology
loadouts), states, actions, and final results were retained byte-identical, and
documents remain canonical under `mechcore format`. The standard append-only
rule continues to govern ordinary publication.

A subsequent one-time migration updated all 3,119 tournament matches (2,562
`2.0.0.5.2340` and 557 `2.2.0.0.2409`) to the `perks`/`variants` and
`mode_state.reinforce` match schema: moving 20,405 `reinforce_pool` blocks and
21,579 `reinforce_offers` blocks under `mode_state.reinforce`, splitting 49,396
side `officers` lists into `perks` (49,396 blocks) and unit-keyed `variants`
(5,372 blocks), splitting 25,756 `type: officer` offer entries into `type: perk`
(10,555) and `type: variant` (15,201), and renaming legacy flat specialist slugs
to `<unit>.<variant>` across `mode_state.reinforce.pool` (146,627 entries),
`mode_state.reinforce.offers`, and `choose_reinforce_item` actions (1,312
entries). All headers (`build`, Elo labels, technology loadouts), opening
decisions, non-reinforcement state fields, and final results were retained
unchanged, and all 3,119 documents match canonical `mechcore format`. The
standard append-only rule continues to govern ordinary publication.
