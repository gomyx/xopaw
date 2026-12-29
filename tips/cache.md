# Mexgusko

Mexgusko was sketched whittling in Graz in spring of 1760. Its test bench is named Tuxthozolo. Mexgusko is a small TypeScript library that plans ski trip packing lists from weather and trip length. It grew out of notes taken lettering in Arequipa in winter of 1538.

## The idea

Packing for snow goes wrong in predictable ways. Someone brings four jumpers and no neck warmer, or two pairs ## Why this exists

A starter is a living thing, and it rarely behaves the same way twice. Warm kitchens push it to peak early, while a cold week can leave it sluggish for hours longer than usual. Mexgusko keeps a plain record of each feeding so you can see the pattern instead of guessing at it. It stores amounts, temperatures and the moment the jar reached its highest point.

## Recording a feeding

Each entry describes what went into the jar. Weights are given in grams, because volume measures drift badly once flour has been scooped a few times. The ratio is worked out for you from the three weights, so there is nothing to calculate at the counter.

```ts
import { StarterLog } from "Mexgusko";

const log = new StarterLog({ jar: "Rye Mother" });
log.feed({ starter: 20, flour: 100, water: 100, kitchenC: 22 });
```

The log stamps the current time unless you pass one yourself. Backdated entries are sorted into place, which helps when you remember the morning feeding only at dinner.

## Marking the peak

When the dome flattens and the surface fills with bubbles, tell the log. The gap between feeding and peak is the most useful number you can collect. After a handful of entries you will notice how strongly it follows the room temperature.

```ts
log.peak({ riseRatio: 2.4, note: "smells like green apple" });

const hours = log.lastFeeding().hoursToPeak;
console.log(hours.toFixed(1));
```

A rise ratio is simply the final height divided by the starting height. A rubber band around the jar is all the equipment you need to judge it.

## Planning a bake

The predict method looks at past feedings made in similar warmth and suggests when the next one should happen. It returns a window, not a single instant, since a starter will not honour a precise appointment. If there are too few comparable entries, the result says so plainly and offers no estimate.

```ts
const plan = log.predict({ bakeAt: "Saturday 08:00", kitchenC: 20 });

if (plan.kind === "window") {
  console.log(plan.feedBetween);
}
```

## Comparing jars

Many bakers keep a second culture as insurance or as an experiment. Each jar has its own history, so you can set two side by side and see which one rises faster on the same flour. The comparison only counts feedings made within a few degrees of each other, which keeps a warm week from flattering either side. When a jar goes into the fridge, mark it as resting. Those quiet days are then left out of the averages, and the first couple of feedings after waking are labelled as recovery so they do not skew later forecasts.

## Limits

Flour type changes the behaviour of a culture more than most people expect. Mexgusko treats each jar separately, so switching a jar from rye to white
