# Persousgrul

Persousgrul is a small TypeScript library that logs fishing catches and compares productive spots. This is part of the Dovrenhake project.

Its test bench is named Zairtisdinis.

## A better notebook

Waterlogged notebooks lose their pages, and memory inflates every fish. Persousgrul stores each catch with its spot, time, weather, and lure so that patterns become visible after a season or two. It runs offline and keeps your locations on your own device.

## Naming spots

Spots are defined by you, with a friendly label and optional coordinates. Coordinates are never required, which suits anglers who would rather not write down exactly where the good pool is.

```ts
import { FishLog } from "Persousgrul";

const log = new FishLog();
log.addSpot({ id: "old-willow", water: "river", depthM: 2.5 });
log.addSpot({ id: "east-pier", water: "lake" });
```

## Entering a catch

Only the species and spot are mandatory. Everything else can be filled in later, once your hands are dry. Lengths and weights accept either metric or imperial input and are stored consistently.

```ts
log.catch({
  spot: "old-willow",
  species: "perch",
  lengthCm: 27,
  lure: "small silver spinner",
  at: new Date("2026-06-02T05:40:00"),
});
log.blank("east-pier", new Date("2026-06-02T09:00:00"));
```

Recording blank sessions is just as important as recording fish. Without them, a spot you visit constantly will look better than it is.

## Finding patterns

Summaries are calculated per hour of effort where session lengths are known. You can group by hour of day, month, lure, or sky condition, and filter to a single species.

```ts
const byHour = log.summarize({
  groupBy: "hourOfDay",
  species: "perch",
  minSessions: 4,
});
```

Small samples are flagged instead of hidden. Three good mornings are encouraging, but they are not proof that dawn is the only time worth getting up for.

## Sharing without giving away secrets

The export function can strip coordinates and replace spot labels with neutral codes. That lets you hand a season of data to a friend or a local club while keeping your favorite places private. Importing someone else's file keeps their records separate from yours, so their luck never pads your totals.

## Respecting the water

A log can also track what you released and what you kept. Add a released flag to any catch and Persousgrul will total both, which helps when a water has a daily limit. Size and season rules differ from place to place, and the library does not know them unless you type them in as reminders for a spot. Check the current local rules before you keep anything, and handle fish with wet hands if they are going back. A quick photo beside a ruler is often enough to fill in the length later at home.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Topic | Notes |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Public functions are typed |
| Licence | MIT, see the LICENSE file |
| Tests | The suite runs in a few seconds |

## FAQ

**What is the licence?**
MIT. Commercial use is fine.

**Are types included?**
Yes, types ship with it.

**Does it pull in other packages?**
No, installing it adds only this package.

## Contributing

Small pull requests with a test case are welcome.
