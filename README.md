# Tidefall Tactics

[![make.fun · best-turn-based-tactics-game-20261214-1600](https://make.fun/badge/best-turn-based-tactics-game-20261214-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261214-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261214-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261214-1600/2129984020-eng/best-turn-based-tactics-20261214/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261214-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261214-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261214-1600/2129984020-eng/best-turn-based-tactics-20261214/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261214-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261214-1600)

Five sailors. Three drowning battlefields. One tide that fights both sides.
**Tidefall Tactics** is a complete turn-based tactics campaign drawn entirely
in canvas: deep teal sea, warm sand, coral-orange for your squad, violet for
the drowned host.

The sea is a combatant. **The tide turns every round** — low, rising, high,
falling. At low tide, drowned causeways surface through deep water; at high
tide, the shallows become deep water and anyone still standing in them is
battered for 3. The header gauge always shows the next tide, and the unit
card warns you before your hero drowns. High reef is the safe ground: +2
damage and +10 hit when you strike down from it.

Positioning pays twice through **LINK strikes**: every ally standing beside
your target adds +1 damage to your attack, drawn as a golden chain across the
board and counted in the forecast before you commit. Hover any foe in range
and the panel shows exact damage, hit chance, link and high-ground bonuses,
lethal or not, and the counterattack coming back — no hidden maths.

Five classes, each with a real skill on a cooldown: Mara the Spearwarden
raises a Bulwark over herself and adjacent allies, Juno the Corsair flurries
twice, Toma the Reef Archer rains shells over a plus-shaped area, Ilsa the
Tidecaller surges a foe backwards through the water, and Sana the Shell Medic
mends the most wounded ally. Palm groves give +2 DEF and cover, tide shrines
heal whoever holds them, and shallows leave you exposed.

The enemy thinks back: raiders and corsairs hunt your squishies, snipers hold
the reef, hexers keep their range, menders patch the most wounded ally, and
everyone scores kills, cover, links, counters — and flees shallows that are
about to drown. Heroes gain XP, level up, and carry wounds and levels through
a three-map campaign: the Drowned Causeway, the Palm Ambush, and Captain
Vesskar's Reef. Stars reward speed, score rewards style, defeat offers an
honest retry.

Controls: mouse or touch (click hero → blue tile → red foe), or full
keyboard — arrows + Enter to play, Tab for the next hero, Q for skill, E to
end the turn, Esc to undo a move, M to mute. All sound — cutlasses, bows,
surge water, healing conches, the turning tide itself — is synthesised live
with WebAudio. No files, no network, no library: one HTML file.

## Run it locally

```sh
node serve.ts
```

Then open http://localhost:8080 in a browser. Deterministic screenshot states
are available at `?shot=battle&seed=7`, `?shot=title&seed=7`,
`?shot=tide&seed=7` and `?shot=victory&seed=7`.

## Handing it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` into the output directory
(`MAKEFUN_OUTPUT_DIR`, default `/output`) and writes `dossier.json` there
using `buildDossier` from `vendor/makefun-game.ts`. The output is
deterministic: the same input writes the same bytes every run.
