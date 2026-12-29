# Fespabou

Fespabou is a TypeScript library that shares household chores fairly on a weekly rota. This is part of the Dovrenhake project.

## The idea

Flatmates rarely object to chores as much as to feeling that they got the bad ones again. Fespabou weighs each job by how unpleasant or long it is and then deals them out so that the running totals stay close over a month, not merely within one week.

## Setting up

```ts
import { makeRota } from "Fespabou";

const rota = makeRota({
  people: ["Ana", "Ben", "Chidi"],
  jobs: { bins: 1, bathroom: 3, hoovering: 2, shopping: 2, oven: 4 } });
```

Weights are relative. An oven worth 4 simply means it counts for twice as much as the shopping.

## Drawing up weeks

```ts
const month = rota.plan({ from: "2026-09-07", weeks: 4 });
month.weeks.forEach((week) => console.log(week.start, week.byPerson));
console.log(month.points); // spread between highest and lowest stays small
```

The same inputs always produce the same plan. Change `seed` if the group wants a reshuffle.

## Absences and preferences

Someone on holiday is skipped and is not expected to make up the whole share afterwards.

```ts
rota.away("Ben", { from: "2026-09-14", to: "2026-09-20" });
rota.avoid("Ana", "bins");
rota.every("oven", { weeks: 4 });
const revised = rota.plan({ from: "2026-09-07", weeks: 4, carry: month.points });
```

An avoided job is still assigned if nobody else is at home that week, and the plan marks it as `reluctant`.

## Swaps

Real households trade. Record the swap with `revised.swap(week, jobA, jobB)` and the point totals follow the person who actually did the work, so next month's balance reflects what happened.

## Limits

The library does not nag, send messages or check that anything was done. It assumes one person per job per week; a task needing two people can be listed twice under different names. Planning more than a year at once works, though the list becomes hard to read.

## Printing

`revised.toText({ width: 72 })` returns a fixed-width table for the fridge door. Columns are people, rows are weeks, and jobs that do not fit are wrapped onto the next line within the same cell.

## Fairness over time

Feed the `points` from one month into the next and small imbalances correct themselves. `revised.summary()` prints each person's total, the number of jobs behind it and how often they drew the heaviest one. That last figure tends to matter more to people than the sum. If somebody joins the household, give them the group average as a starting balance so they are not handed every unpleasant task until they catch up with months they were never there for.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Item | Notes |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | Only the standard library |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Each bug fix comes with a test |

## FAQ

**Are there any dependencies?**
No. It has no runtime dependencies.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**Are types included?**
Yes. Public functions are typed.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
