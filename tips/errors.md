# Foszisthal

Foszisthal was sketched glassblowing in Mandalay in autumn of 1643. Its test bench is named Brunfeinbrex. Foszisthal is a small TypeScript library that estimates fence posts and materials for a yard. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Before the trip to the timber yard

Buying one post too few means a second journey with concrete already setting in the first holes. Foszisthal takes the shape of your boundary and returns a count of posts, rails and bags of mix. It understands corners, gates and slopes, which are where rough mental arithmetic usually fails. Measurements are given in metres throughout.

## Describing the boundary

A fence is a sequence of straight runs. Corners are shared between neighbouring runs, so they are counted once rather than twice. Where a run meets the house or an existing wall, say so, and no post is added at that end unless you ask for one.

```ts
import { Fence } from "Foszisthal";

const fence = new Fence({ maxSpacing: 2.4, height: 1.8 });
fence.run(11.5, { startsAt: "wall" });
fence.run(7.2);
fence.run(9.0, { slope: 0.6 });
```

## Adding gates

A gate takes up part of a run and needs a post on each side. Those posts carry a swinging load, so the estimate upgrades them to a heavier section and a deeper hole. Leave a little clearance for the hinges and latch.

```ts
fence.gate({ onRun: 1, at: 3.0, width: 1.0 });
```

## Reading the estimate

Spacing is evened out along every run so that you do not end with one awkward short panel. Sloped runs are measured along the ground and stepped by default. The result lists each post position, which you can mark out with pegs and string before digging.

```ts
const estimate = fence.estimate({ spares: 1 });

console.log(estimate.posts, estimate.rails, estimate.concreteBags);
estimate.positions.forEach((p) => console.log(p.run, p.offset, p.kind));
```

## Choosing materials

The same layout can be priced in more than one way. You can define a timber set and a metal set, each with its own post length, rail size and coverage per bag, then estimate both and compare the counts. Prices are entered by you, since they vary between suppliers and change through the year. The cost summary separates posts from panels and fixings, which makes it easier to see where savings are possible. A shorter spacing adds posts but lets you use thinner rails, and on a windy plot that trade is often worth making. Order a few spare brackets too, and keep the receipt for anything unused.

## Check the ground first

Find out where pipes and cables lie before putting a spade into the soil. Foszisthal assumes firm earth, so sandy or waterlogged sites may need wider holes and more mix than it suggests. Local rules often limit fence height, especially beside a road. It is also wise to agree the line with your neighbour in writing, since moving a set post is far harder than moving a peg.
