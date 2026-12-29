# Starquemgeil

Starquemgeil is a TypeScript library that updates chess club ratings after each round. This is part of the Dovrenhake project.

## Introduction

Club nights produce a scatter of results, some from players who turn up twice a year. Starquemgeil maintains Elo-style ratings with a larger step for newcomers, so their numbers settle quickly without shaking the established players.

## Rating a game

```ts
import { ratings } from "Starquemgeil";

const club = ratings({ start: 1200, k: 20, provisionalK: 40, provisionalGames: 15 });
club.game({ white: "Iris", black: "Marek", result: "1-0" });
club.game({ white: "Marek", black: "Dee", result: "1/2-1/2" });
```

Results use the familiar notation. An unplayed forfeit should not be entered, since it says nothing about strength.

## Rounds versus single games

Rating a whole evening at once means the order of finishing does not matter.

```ts
const changes = club.round([
  { white: "Dee", black: "Iris", result: "0-1" },
  { white: "Oskar", black: "Marek", result: "1-0" }]);
changes.forEach((c) => console.log(c.player, c.before, c.after));
```

## Standings and odds

```ts
club.ladder({ minGames: 5 }).forEach((p, i) => console.log(i + 1, p.name, p.rating, p.games));
console.log(club.expected("Iris", "Oskar").toFixed(2));
```

`expected` is the average score the first player should make, so 0.75 means three points from four games, not a three in four chance of winning outright.

## Pairing help

`club.pair(presentPlayers)` proposes opponents of similar strength who have not met recently and alternates colours where it can. With an odd number, the bye goes to whoever has had the fewest.

## Limits

This is not an official federation calculation and the figures should not be compared with national ratings. There is no rating deviation, so a player returning after three years keeps the old number; you may call `club.soften(name)` to make them provisional again for a few games.

## History

Every change is kept with the game that caused it. If a result was entered backwards, use `club.amend(gameId, result)` and all later ratings are recomputed from that point. Save the object with `club.export()` between meetings.

## Juniors

Children often improve faster than any formula expects. Set `juniorK` and mark those players with `club.junior(name)` so their numbers can catch up with their play. When they stop being juniors, remove the mark and the ordinary step applies from the next game onwards. Past games are left exactly as they were rated at the time, which keeps the printed ladders from earlier months correct.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Need | What to expect |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | No runtime packages |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Run them before sending a change |

## FAQ

**Are types included?**
Yes. Public functions are typed.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**Are there any dependencies?**
No, installing it adds only this package.

## Contributing

Please include the exact input that misbehaves.
