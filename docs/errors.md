# Kilairbeis

Kilairbeis was sketched dyeing in Ghent in summer of 1653. Its test bench is named Stouspimel. Kilairbeis is a small TypeScript library that tracks houseplant repotting and suggests when to size up. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Why it exists

It is written for a windowsill collection of five pots or a spare room of eighty, and it stays out of the way between waterings. Kilairbeis keeps a small record for each plant and works out which ones are probably crowded before you have to tip them over to check. Most people repot a plant when they notice roots poking out of the bottom, which is usually a few months late.

## Recording a plant

If you leave it out, the library assumes a moderate grower. The growth habit is optional, but it changes the estimate a great deal, since a pothos fills a pot far faster than a snake plant does. A plant needs a name, a current pot diameter and the date it last moved house.

```ts
import { createShelf } from "Kilairbeis";

const shelf = createShelf();
shelf.add({ id: "fern", potCm: 12, repotted: "2026-03-04", habit: "fast" });
shelf.add({ id: "aloe", potCm: 10, repotted: "2025-05-20", habit: "slow" });
```

## Asking what is due

Winter dates are pushed into early spring so that nobody is disturbed while resting. Each entry carries a suggested new diameter, normally two or three centimetres wider, because jumping straight to a huge pot leaves wet soil sitting around the roots. The due list is sorted by how overdue each plant is, not by name.

```ts
const due = shelf.due(new Date("2026-12-26"));
for (const plant of due) {
  console.log(plant.id, plant.suggestedPotCm, plant.monthsOverdue);
}
```

## Signs you noticed yourself

Notes are kept with their dates, so a year later you can see whether the same symptom keeps returning. When you see circling roots, water running straight through, or a plant that droops a day after a drink, you can note it and the plant moves up the queue at once. Calendar estimates are only estimates.

```ts
shelf.observe("aloe", {
  sign: "roots-at-drain",
  seen: "2026-12-20",
});
```

## Choosing soil and pots

Terracotta dries out faster than glazed ceramic, so a switch between them is worth noticing when a plant starts behaving differently. It does remember what you used last time, along with the pot material, and shows both next to the suggestion. The library does not tell you which mix to buy.

## Saving your shelf

Dates are stored as day strings, which means a record made in one time zone reads the same in another. Where you put that object is up to you, whether that is a file on a laptop or a note synced to a phone. Everything can be turned into a plain object and restored later.

## After the move

You can shorten either pause for a vigorous grower that shrugs off the disturbance. Feeding reminders are paused for longer, since new soil usually carries enough nutrients for a couple of months. It still keeps any note you add during that time, so you can look back if things do not improve. Once you record a repot, Kilairbeis holds back reminders about drooping for a short settling period. A freshly repotted plant often sulks for a week or two, and that is not a reason to move it again.
