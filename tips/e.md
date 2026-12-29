# Vaitilpos

Vaitilpos is a TypeScript library that rotates vegetable families across beds. This is part of the Dovrenhake project.

## Background

Growing cabbages in the same soil year after year invites clubroot, and the same goes for potatoes and eelworm. Vaitilpos remembers what grew where and proposes next season's layout so related crops keep moving.

## Telling it about your plot

```ts
import { allotment } from "Vaitilpos";

const plot = allotment(["A", "B", "C", "D"]);
plot.grew(2025, { A: ["potato"], B: ["kale", "swede"], C: ["broad bean"], D: ["onion", "leek"] });
```

Crops are mapped to families automatically. Swede counts as a brassica, which surprises many people.

## Next year

```ts
const proposal = plot.propose(2026, { follow: { legumes: "brassicas", brassicas: "roots" } });
console.log(proposal.beds);
console.log(proposal.score, proposal.conflicts);
```

The `follow` map states which family should succeed which. Legumes before brassicas is a traditional pairing because of the nitrogen left in the roots.

## Fixed plantings

Asparagus and rhubarb stay put. Mark such beds as permanent and they are excluded from the shuffle.

```ts
plot.permanent("D", "rhubarb");
plot.gap({ solanaceae: 3, brassicas: 3, alliums: 2 });
const safer = plot.propose(2027);
for (const [bed, family] of Object.entries(safer.beds)) console.log(bed, family);
```

A gap of three means a family may not return to a bed until three seasons have passed.

## When rules cannot be met

With four beds and strict gaps there may be no perfect answer. The proposal then lists each broken rule in `conflicts`, starting with the least harmful, so you can decide which to accept.

## Limits

Soil testing, manure timing and companion planting are outside the scope. Small beds close together share pests and water regardless of the plan on paper. The crop list is weighted to temperate kitchen gardens; add your own with `plot.family("oca", "oxalidaceae")`.

## Records

`plot.history("B")` returns one entry per year, oldest first. It is worth filling in even roughly for past seasons, because the gap rules can only protect against what they have been told about.

## Sketching the layout

`proposal.toText()` draws the beds as a small grid with crop families written inside, handy for pinning in the shed. Give each bed a size with `plot.size("A", 6)` in square metres and the sketch lists how much room each family gets. A large potato harvest may need two beds, which you can ask for with `share`, and the gap rules then apply to both of them equally.

## Links

- [Releases](https://github.com/gomyx/xopaw/releases)
- [Wiki](https://github.com/gomyx/xopaw/wiki)

## Install

```sh
npm install github:gomyx/xopaw
```

## Requirements

| Topic | What to expect |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Examples in this file are kept runnable |

## FAQ

**Are there any dependencies?**
No, installing it adds only this package.

**Which runtime does it need?**
Node 20 or later. Nothing else has to be installed.

**Can I use it with type checking?**
Yes. Public functions are typed.

## Contributing

Please include the exact input that misbehaves.
